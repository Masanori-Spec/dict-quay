# DictQuay 1.0

[配布ZIPをダウンロード](./DictQuay-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Parquet dictionary-code reconciliation

The first Parquet row group maps reader-local code 0 to OPEN and 1 to PACK. Another maps 0 to PACK and 1 to CLOSED. Concatenating the integer codes directly can put inventory quantities into the wrong categories while leaving the grand sum unchanged. A label may also be split across several codes. A stable shared vocabulary must be explicit.

DictQuay reads the actual **Arrow dictionary arrays produced by the Parquet reader** for each file/row group, compares local code meanings, reports true label totals versus the deliberately wrong assumption that every chunk uses the first dictionary, and optionally writes a new Parquet with an explicit user-ordered global_code column and embedded codebook. It preserves decoded labels, exact signed int64 measures, nulls and source file/row/group/chunk provenance. It does not treat reader codes as on-disk Parquet page IDs.

## Run

Python 3.10+ / PyArrow 25.0.1 (free official package in requirements.txt). Use a trusted installed environment or package registry. pandas 2.2.3 needed only for the synthetic control. No account, network or upload at runtime.

    python dict_quay.py audit examples/batch-a.parquet examples/batch-b-plain.parquet examples/batch-empty.parquet
    python dict_quay.py audit examples/batch-a.parquet examples/batch-b-plain.parquet examples/batch-empty.parquet --plan examples/codebook-plan.json
    python dict_quay.py export examples/batch-a.parquet examples/batch-b-plain.parquet examples/batch-empty.parquet --plan examples/codebook-plan.json --output reviewed.parquet
    python dict_quay.py inspect reviewed.parquet

Inputs are explicit local Parquet files, in desired row order, with exactly two columns in this order:
- category: nullable UTF-8 string, native text dictionary reader; exact strings (empty string distinct from null).
- measure: non-null int64, signed. Exact sums are printed as decimal strings rather than JSON numbers so consumers cannot round large totals.

Audit without plan gives ordered input_sha256, dictionary chunks/provenance, code/label maps and the comparison. Build a plan like the following, substituting all input hashes in the same order:

    {
      "input_sha256": ["FIRST_HASH", "SECOND_HASH"],
      "vocabulary": ["CLOSED","OPEN","PACK","保留",""]
    }

The vocabulary is an ordered unique list of non-null text labels, case/whitespace/Unicode exact. Index 0 is the first entry. Audit the same plan and use it for export. Every actually observed non-null label must appear in the vocabulary; unused declared dictionary labels don't require codes unless observed. Missing observed labels withhold the entire export, not drop rows or allocate speculative codes. Extra vocabulary entries are reported. Explicit input repetition deliberately repeats rows; the tool does not deduplicate. The source hashes and actual native readback are checked before output, followed by a file byte readback. New path required; source files never written. A failed I/O write can leave a partial file.

Audit exits 0 even when status is blocked; read status. export 0 is verified output, 2 is withheld due to missing vocabulary or output size bound, 1 malformed/unsupported/stale hashes/native mismatch/I/O error. inspect 0 means internal metadata/codebook/provenance consistency, not proof of original-source completeness.

## Receipt

- chunks have source file ordinal, row-group/chunk ordinal and first source row, original native index type/ordered flag, dictionary entries with 0-based local code, exact text, observed count and integer measure sum, plus null count/sum. File/row/group/chunk ordinals are 1-based. Metadata row groups can include empty groups with no reader-returned chunk.
- code_map: local integer code -> declared labels, actually used labels and their exact contributions. observed_code_collisions counts codes used for multiple labels. declared_code_collisions also sees unused dictionary entries.
- label_map: exact label -> declared/used indices. observed_label_splits counts labels actually using multiple indices.
- native_unified_dictionary: actual Arrow unify_dictionaries on normalized int32 string dictionaries; verified decoded values, not a user-selected or durable business codebook.
- true_categories is grouping by decoded label (null separate). naive_first_dictionary_categories uses the first actually returned chunk's dictionary for all local indices; absent code becomes a separate unresolved bucket, never null. This is an explicit erroneous interpretation model, not a claim that Parquet/Arrow readers inherently misread data. category_deltas displays counts/signed sum difference. Wrong/unresolved row count, out-of-range count, signed and absolute sums reveal cancelation risks. A grand sum can agree in spite of many misassignments.
- output schema: source_file, source_row, row_group, source_chunk, category, measure, local_code, global_code. Null category has both codes null. The ordinary int32 global_code is the stable code, not an inferred physical dictionary index. Metadata dictquay.vocabulary.v1 stores ordered codebook, dictquay.input_sha256.v1 stores source hashes, and dictquay.format marks version. Output is independently reopened with native Arrow, every row and metadata compared. inspect checks the embedded codebook against stored categories/codes, plausible ordered provenance and exact totals. Without originals it cannot verify local-code provenance or all source rows; it explicitly reports source_completeness_proven=false.

## Synthetic example

Two nonempty files (dictionary and plain physical encoding) plus an empty file. 16 rows, 5 metadata row groups, 4 native returned chunks. First dictionary OPEN/PACK. Actual local code collisions 3, split labels 3; interpreting all codes against first dictionary misassigns or leaves unresolved 9 rows, including 3 out-of-range. Wrong signed measure sum 46, absolute 54. True OPEN total -4, naive OPEN total 16. Native unification order is distinct from intentionally chosen vocabulary. ready-output.parquet preserves all 16 decoded labels and amounts; stable vocabulary has one unused entry. The missing-label plan withholds output. A real pandas label-based aggregation independently gives the same correct category sums; pandas readback checks output labels/measure.

## Limits

- Trusted local non-nested Parquet only, two exact ordered columns. Does not migrate arbitrary other columns, infer schemas, merge missing columns, normalize text, model floats/decimal amounts, repair native Parquet on-disk pages, or infer the meaning of dictionary codes outside the captured read. Actual local indices may differ across reader versions/configuration; compare only this execution.
- Input files individually ≤8 MiB, total ≤32 MiB, ≤16 explicit files, ≤20,000 rows, 128 metadata row groups, metadata uncompressed total ≤64 MiB, ≤2048 labels per dictionary and vocabulary, ≤16,384 dictionary entries total, category ≤4096 UTF-8 bytes, plan ≤64 KiB, output ≤8 MiB. External column-chunk file_path rejected before reading data; only local BufferReader. Duplicate/null actual dictionary entries unsupported; null indices supported. No hostile-file sandbox guarantee; use trusted files.
- Native dictionary unification is a read-side cross-check of decoded values. Explicit remapping via codebook is a separate output with plain encodings and a durable ordinary int32 global code, not rewriting source compression. Output may be larger than dictionary-compressed input; size guard refuses if needed.
- Tested Linux Python 3.12.16, PyArrow 25.0.1, pandas 2.2.3 control. Other versions/platforms, external BI/SQL systems, real production datasets and categorical dictionary semantics outside Arrow untested. No numeric overflow in Python audit sums, but downstream aggregators may have narrower numeric width.

## Primary-source distinction

[Parquet column chunks](https://parquet.apache.org/docs/file-format/data-pages/columnchunks/) and [encodings](https://parquet.apache.org/docs/file-format/data-pages/encodings/) describe dictionary page/index scope. [PyArrow ParquetFile](https://arrow.apache.org/docs/25.0/python/generated/pyarrow.parquet.ParquetFile.html) exposes read_dictionary and row groups; [ChunkedArray](https://arrow.apache.org/docs/25.0/python/generated/pyarrow.ChunkedArray.html) provides unify_dictionaries. DictQuay uses that actual reader and native normalization, adds a worked erroneous-first-dictionary aggregation comparison with exact measures, explicit ordered codebook review/export and output provenance. It is not a new compression or encoding algorithm.

Existing SchemaQuay audits Parquet schema union and absent-vs-stored nulls; QuoteBerth audits CSV quoting/null policies; JoinPolarity compares SQL key collation. DictQuay instead compares reader-local categorical indices and explicit stable codes. Masanori-Spec repository search parquet dictionary category index gave no matches; prior work compared from known portfolio documentation (limited inventory, no novelty or demand claim).

## Verification

    python tests/oracle.py
    python tests/guards.py

144 generated batches / 360 actual files, 4291 rows, 1603 metadata row groups, 1566 native chunks. 819 dictionary-encoded and 784 plain physical category groups. Independent expected local dictionaries, exact signed integer sums, declared/used code mapping, first-dictionary misassignments and full native output compare; 2793 wrong/unresolved rows, 707 out-of-range, 416 collisions and 589 label splits, 804 null rows. 114 emitted batches / 3347 rows, 30 withheld, 114 internal output inspections, 8582 decoded source values verified. Reverse 29 batches: 18 naive aggregate differences, correct label totals invariant. Exact repetition of all 144 audits, 61 guard/control CLI invocations including unused dictionary entries, canceling wrong signed amounts, beyond-int64 sums, missing labels, invalid schema and tampered output checks. Reports in verification/.

The real fixture CLI generator and pandas controls run in a new copy without existing examples (move examples aside first): python tests/fixtures.py.
