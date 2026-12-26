# SeqEndpointReceipt 1.0

[配布ZIPをダウンロード](./SeqEndpointReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Audit changes to bounded numeric sequences around GNU seq. Start, increment, limit, default operands, rounding, width and separator changes can affect count, mathematical endpoint, display tokens or their boundaries. Declare observations to preserve, allow only specific alternatives, and generate a minimum-edit receipt with real GNU stdout verification and mathematical term provenance.

日本語（配布ZIP内: README.ja.md） · Evidence and validation（配布ZIP内: VALIDATION.md） · [MIT](LICENSE)

## Try offline

Existing trusted GNU seq **9.7**, LC_ALL=C and locale charmap ANSI_X3.4-1968, Python 3.10+ intended (3.12.16 verified). No installation, network, accounts, fees, shell or arbitrary arguments. Tiny fabricated decimal lexemes only; the native executable receives a fixed argument template, no input files. Other versions/locales held.

    python3 -B seq_endpoint.py plan examples/01-step-cardinality.json --out receipt.json --export replay
    python3 -B seq_endpoint.py check examples/01-step-cardinality.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir actual-seq > actual.json
    cmp actual.json replay/trace.json
    cmp actual-seq/Main.txt replay/Main.txt

Use fresh paths. In the first example the reference emits 1 through 5 by increment1. The candidate switches to increment2, emitting 1,3,5. One explicitly permitted edit restores reference bytes. See examples/index.json and walkthrough/.

## Actual GNU 9.7/C boundary and conservative exact model

- One positional operand defaults first and increment to 1. Two operands default only increment to 1, even if last < first. Explicit negative increment descends; a direction pointing away from the bound emits nothing. Zero increment is invalid, not a constant sequence. Equal first/limit emits exactly one term for nonzero increment.
- Exact integer-scaled decimal model emits the progression first + i×increment while it stays within the inclusive bound. A nondivisible limit is not forced into the series: 5,-2,0 → 5,3,1; next would be -1. Count, actual last and endpoint_hit are separate; no unbounded or infinite sequence allowed.
- Native fixed-decimal default display in tested GNU9.7 uses maximum fractional precision of first/increment. Last's redundant decimal places alone need not affect precision (1,1,3.000 emits integer tokens). Literal leading zeros and negative zero can change presentation.
- Explicit precision is generated as exactly %.Nf (N=0–8). The model rounds **exact decimal values half-even** with sign and negative zero preserved. GNU uses floating arithmetic/formatting and can differ. Actual example: with 0.25,0.1,0.75, precision1, the exact model gives 0.2,0.4,0.4,0.6,0.6,0.8 but native gives 0.2,0.3,0.4,0.6,0.6,0.8. Any disagreement is hold_native; modeled and actual bytes are evidence only, not certified output. Actual token cardinality can also disagree: seq with 0,-0.1,0, precision0 and empty separator outputs 0-0 LF rather than the one exact term 0 LF. The extra displayed token is also held. This is not a GNU floating-point emulator.
- Identical displayed tokens can represent distinct terms. 0,0.5,2 with precision0 produces 0,0,1,2,2; count5, distinct tokens3, collision_count2. Rounding can also place a displayed token beyond the mathematical interval; exact term membership remains separate (0,0.6,0.9 with precision0 displays 0,1).
- equal_width uses native -w, no simultaneous explicit precision. Model uses first/last lexical integer width (minimum one digit, minus sign counted, plus ignored) and default display precision; zero pads after sign. Example 2,3,10 gives 02,05,08 even when 10 is never emitted. Native agreement gates every profile; other shapes and runtime precision differences may hold.
- A separator is inserted only between tokens, terminal LF only if at least one term. Even empty separator can be used (1,1,2 and single 12 can both give bytes 12 LF). Modeled token and separator spans disambiguate only when the full native output agrees. An empty sequence produces zero bytes.

## Contract

Exact version, steps, fixtures, views:

    {
      "version":1,
      "steps":[{
        "old":{"first":"A","increment":"B","last":"C","precision":null,"equal_width":false,"separator_hex":"0a","locale":"C"},
        "choices":[
          {"first":"A","increment":"D","last":"C","precision":null,"equal_width":false,"separator_hex":"0a","locale":"C"},
          {"first":"A","increment":"B","last":"C","precision":null,"equal_width":false,"separator_hex":"0a","locale":"C"}
        ]
      }],
      "fixtures":{"Main":{"operands":{"A":"1","B":"1","C":"5","D":"2","E":"0"},"probes":["0a","2c"]}},
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
    }

Integer version1; steps1–48 each old and choices1–5 distinct allowed, index0 candidate, old not auto-permitted. Fixtures1–6, fixed operand slots A/B/C/D/E, probes0–16 distinct nonempty lowercase hex1–8 bytes. Each operand must be a fixed decimal lexeme: optional sign; 1–6 integer digits, optional dot and 0–8 fraction digits, or dot and 1–8 fraction digits. Leading zeros count in lexical width. No exponent, NaN, infinity, hex, thousands separators, whitespace or arbitrary code. IDs ASCII letter then up to31 ASCII alphanumeric/underscore/hyphen. JSON max6,000,000 bytes, strict types, no unknown/duplicate keys or nonfinite constants.

Policy exactly seven keys: first/increment each null or A–E (null default1; null first requires null increment), last A–E, precision null/default or integer0–8, equal_width Boolean (true only if precision null), separator_hex even lowercase hex0–4 bytes (ASCII tab, LF, or printable 0x20–7e only), locale C. Actual argument values start after --, so cannot become options. No arbitrary format string allowed.

Each step independently generates a series from the same fixture's slots. Stage0 is an empty baseline; stage n is nth sequence. No chaining or parsing earlier output. At most128 mathematical terms and 4,096 output bytes per step; if theoretical count is greater than128, native is not called. Cap is protective and no truncation.

## Observations and evidence

state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count/parts/values/tokens/token_spans/term_count/endpoint_hit/first_value/last_value/next_value/direction/distinct_tokens/collision_count/display_outside_count/diagnostic/unsafe_hex.

Parts retain slots and resolved lexemes; mathematical start/limit/step as canonical decimal strings; direction, precision, equal-width modeled width, separator; ordinal0-based, exact_value, display_value, token, token_span in native stdout, separator_before_span (null first), final terminal_span (null if no terms). All spans half-open, empty separator span has length0. Exact and display values canonicalized independently (trailing zeros and negative-zero sign preserved in token or lexeme, not numeric strings). next_value is first + count×step, even when no terms. collision_count = count minus number of distinct token strings. display_outside_count counts rounded displayed numerical values outside the interval between mathematical start and limit. Parts for native_mismatch describe the **model only**, not actual token boundaries; actual raw bytes/diagnostics carried separately. Exact output match is necessary to certify these observations but not a proof of GNU internal arithmetic.

1–60 unique views; at least one hard. id, fixture, stage, metric, target (+probe for count). old preserves reference, candidate preserves initial candidate, soft ranks only. Exact equality incl order. Use both mathematical values and display observations where needed; stdout alone cannot certify a unique sequence. Count byte probes nonoverlapping.

## Minimal repair and fail-closed replay

Reference and candidate checked first. Native disagreement or unsupported runtime ⇒ hold_native (even if another option might be safe), invalid old ⇒ hold_reference_invalid, invalid initial candidate can be repaired; reference/current scope limit ⇒ hold_reference_limit. Other invalid/limit options excluded. Search by increasing number of edited sites; complete full first feasible depth, minimize number of observations changed from initial candidate, then full lexicographic vector. --cap1–10,000 includes initial candidate; old not counted. Interrupted depth hold_cap, all choices infeasible hold_infeasible. Per native timeout4s, no total runtime guarantee.

Exit0 match/repair, 3 hold, 2 invalid contract/I/O/check/receipt limit. Receipt contains canonical contract SHA256, runtime, old/candidate evidence, hard targets and selected policies only on success. check rederives entire receipt incl holds (not a signature). Success export standalone replay.py, recipe/trace/observations JSON and final-step raw .txt per fixture. Intermediate stage outputs remain in trace. The exported script invokes native again and withholds every file if any trace is held. New paths only. Input/output contained in evidence, synthetic data only.

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

No unlimited sequence, scientific notation, general printf format, other versions/locales, production data, performance, security or market demand guarantees. See VALIDATION.md.

Copyright: SeqEndpointReceipt contributors. MIT planner/replay scaffold adapted through DumpRowReceipt, BaseFrameReceipt, JoinFieldReceipt, WordShapeReceipt, NumfmtScaleReceipt, UniqRunReceipt, TabStopReceipt, FoldColumnReceipt, TacBoundaryReceipt and TailWindowReceipt; inherited notices retained.
