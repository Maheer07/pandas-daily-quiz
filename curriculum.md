# Curriculum roadmap & progress

This file is the source of truth for "where we are" in the course. The daily agent reads the **Progress** section below to know what was last covered, picks the next 1-2 topics from the **Roadmap**, advances the pointer, and commits the update alongside that day's question file.

## How to use this file (for the daily agent)

1. Read `Progress` → `last_topic_index` and `day_number`.
2. Today's primary topic = `Roadmap[last_topic_index + 1]` (wrap to the start of "Cycle 2: harder synthesis" once you run off the end of the list).
3. Every 5th day (`day_number % 5 == 0`) is a **review day**: instead of a new topic, write 5 questions that combine/contrast the last 4 topics covered (this is where "close options" distractors matter most — e.g. `.loc` vs `.iloc`, `merge` vs `join` vs `concat`, `axis=0` vs `axis=1`).
4. Read the last 3 files in `questions/` so new questions don't repeat old ones verbatim and can explicitly build on them (e.g. "yesterday you used `.groupby().sum()` — today add `.agg()` with multiple functions").
5. After writing today's question file, update `Progress` below: bump `day_number` by 1, set `last_topic_index` to the topic just covered, set `last_sent_date`, and append one line to the `Log`.

## Progress

- `day_number`: 83
- `last_topic_index`: 67
- `last_sent_date`: 2026-12-30
- `last_topic`: `pivot_table` with custom `aggfunc` and multiple value columns (Cycle 3, Roadmap #67, revisits #27)

## Log

(newest entries at the bottom; one line per day, e.g. `Day 1 — 2026-09-08 — NumPy array creation & dtypes`)

Day 1 — 2026-09-07 — NumPy array creation & dtypes
Day 2 — 2026-09-08 — NumPy indexing & slicing (+ 2 reinforcement Qs on array dtype truncation)
Day 3 — 2026-09-09 — NumPy vectorized ops & broadcasting
Day 4 — 2026-09-10 — NumPy aggregations (sum, mean, min/max, axis=)
Day 5 — 2026-09-11 — Review day (combining Roadmap #1-4: dtypes, indexing, broadcasting, aggregations)
Day 6 — 2026-09-14 — NumPy boolean masking & np.where
Day 7 — 2026-09-15 — Pandas Series: creation, index, basic ops
Day 8 — 2026-09-16 — Pandas DataFrame: creation from dict/list/np.array
Day 9 — 2026-09-17 — Selection with .loc vs .iloc
Day 10 — 2026-09-18 — Review day (combining Roadmap #5-8: boolean masking/np.where, Series, DataFrame creation, .loc vs .iloc)
Day 11 — 2026-09-21 — Boolean filtering on a DataFrame (combining conditions with &/|)
Day 12 — 2026-09-22 — Adding/dropping columns & rows (assign, drop, insert)
Day 13 — 2026-09-23 — Handling missing data (isna, fillna, dropna)
Day 14 — 2026-09-24 — Sorting & ranking (sort_values, sort_index, rank)
Day 15 — 2026-09-25 — Review day (combining Roadmap #9-12: boolean filtering, add/drop columns & rows, missing data, sorting & ranking)
Day 16 — 2026-09-28 — GroupBy basics (groupby().agg()/sum()/mean())
Day 17 — 2026-09-29 — GroupBy with multiple keys & multiple aggregations
Day 18 — 2026-09-30 — Merge/join/concat — differences and when to use each
Day 19 — 2026-10-01 — apply / map / applymap and why to avoid them when a vectorized op exists
Day 20 — 2026-10-02 — Review day (combining Roadmap #13-16: GroupBy basics, GroupBy multiple keys & aggregations, merge/join/concat, apply/map/applymap)
Day 21 — 2026-10-05 — String methods via .str accessor
Day 22 — 2026-10-06 — Datetime handling (pd.to_datetime, .dt accessor, resampling)
Day 23 — 2026-10-07 — Pivot tables & pd.crosstab
Day 24 — 2026-10-08 — Reshaping: melt, pivot, stack/unstack
Day 25 — 2026-10-09 — Review day (combining Roadmap #17-20: string methods via .str, datetime handling, pivot tables/crosstab, reshaping melt/pivot/stack/unstack)
Day 26 — 2026-10-12 — MultiIndex basics
Day 27 — 2026-10-13 — Window functions: rolling, expanding, .shift(), .diff()
Day 28 — 2026-10-14 — Categorical dtype & memory/perf implications
Day 29 — 2026-10-15 — Combining NumPy + pandas (.to_numpy(), applying ufuncs to a DataFrame)
Day 30 — 2026-10-16 — Review day (combining Roadmap #21-24: MultiIndex basics, window functions, categorical dtype, combining NumPy+pandas)
Day 31 — 2026-10-19 — Performance: vectorization vs .apply() vs .iterrows() (why iterrows is a trap)
Day 32 — 2026-10-20 — Multi-step chained operations (filter → groupby → agg → sort in one chain)
Day 33 — 2026-10-21 — pivot_table with custom aggfunc and multiple value columns
Day 34 — 2026-10-22 — Advanced boolean indexing with .isin(), ~, .query()
Day 35 — 2026-10-23 — Review day (combining Roadmap #25-28: performance vectorization vs apply/iterrows, multi-step chained operations, pivot_table custom aggfunc, advanced boolean indexing)
Day 36 — 2026-10-26 — Merging with mismatched keys, indicator=True, validating merge cardinality
Day 37 — 2026-10-27 — groupby().transform() vs .agg() vs .apply() — when each is required
Day 38 — 2026-10-28 — Handling duplicate data (duplicated, drop_duplicates, subset logic)
Day 39 — 2026-10-29 — Memory/dtype optimization (downcast, category, astype)
Day 40 — 2026-10-30 — Review day (combining Roadmap #29-32: merge mismatched keys/indicator/validate, groupby transform vs agg vs apply, duplicate handling, memory/dtype optimization)
Day 41 — 2026-11-02 — NumPy broadcasting edge cases & shape mismatches (note: corrected `last_topic_index` pointer from 31 to 32 before advancing — Day 40's review covered through Roadmap #32, so today correctly starts at #33 rather than repeating #32)
Day 42 — 2026-11-03 — NumPy linear algebra basics (np.dot, @, np.linalg)
Day 43 — 2026-11-04 — Custom .agg() with named aggregations (pd.NamedAgg)
Day 44 — 2026-11-05 — Time series resampling + rolling combined
Day 45 — 2026-11-06 — Review day (combining Roadmap #33-36: NumPy broadcasting edge cases & shape mismatches, NumPy linear algebra basics, custom .agg() named aggregations, time series resampling + rolling combined)
Day 46 — 2026-11-09 — Working with JSON/nested structures via json_normalize (Roadmap #37)
Day 47 — 2026-11-10 — Method chaining style vs step-by-step (readability/perf tradeoffs) (Roadmap #38)
Day 48 — 2026-11-11 — Common gotchas: SettingWithCopyWarning/ChainedAssignmentError, views vs copies (Roadmap #39, verified live against installed pandas 3.0.5 Copy-on-Write behavior)
Day 49 — 2026-11-12 — Mixed review: merge/validate/isin, groupby agg vs transform index-alignment bug, str+datetime pivot, broadcasting shape mismatch, duplicates vs chained-assignment contrast (Roadmap #40 — completes Cycle 2; next run should plan Cycle 3 per the note below, all questions "spot the bug"/"predict output" style, verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 50 — 2026-11-13 — Review day (combining Roadmap #37-40: json_normalize record_path/meta, method chaining broken by inplace=True, fancy-vs-basic .iloc views/copies under Copy-on-Write, merge validate many_to_one vs one_to_one) — completes Cycle 2; Cycle 3 roadmap (topics 41-80, same 40 concepts but "spot the bug"/"predict exact output" style only) added below, verified live against installed pandas 3.0.5 / numpy 2.5.3
Day 51 — 2026-11-16 — Cycle 3 begins: NumPy array creation & dtypes, harder style (Roadmap #41, revisits #1 — int/bool/str dtype promotion, NumPy 1.24+ ragged-array ValueError, np.array vs np.asarray copy semantics, NumPy 2.x strict scalar-overflow OverflowError vs silent array-arithmetic wraparound, .view() byte reinterpretation vs .astype() value conversion; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 52 — 2026-11-17 — NumPy indexing & slicing, harder style (Roadmap #42, revisits #2 — negative/step slicing order-of-operations, basic-indexing views vs pandas CoW independence, basic-slice views vs fancy-indexing copies head-to-head, in-place boolean-mask assignment vs copy-on-read, multi-axis negative-step reversal on a 2-D grid; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 53 — 2026-11-18 — NumPy vectorized ops & broadcasting, harder style (Roadmap #43, revisits #3 — trailing-axis broadcasting rule vs row-wise shape mismatch, scalar broadcasting for mean-centering, column-vector × row-vector outer-sum broadcast, row-wise weight multiply vs mismatched-axis `ValueError`, dtype-promotion widening that avoids Day 51 Q4's `int8` wraparound; verified live against installed numpy 2.5.3)
Day 54 — 2026-11-19 — NumPy aggregations, harder style (Roadmap #44, revisits #4 — axis=0 vs axis=1 sum on a 2-D grid, `.sum()` reduction dtype promotion that avoids Day 53 Q5's elementwise `int8` wraparound, `argmax` flat index vs per-axis index vs coordinate-tuple confusion, `keepdims=True` mean-centering vs the Day 53 Q1 broadcasting `ValueError`, `nan` propagation in `sum`/`mean` vs `nansum`/`nanmean`; verified live against installed numpy 2.4.6 / pandas 3.1.1)
Day 55 — 2026-11-20 — Review day (combining Roadmap #41-44: `int8` OverflowError on an out-of-range basic-indexing view write followed by a valid one, fancy-vs-basic column indexing copy/view contrast, weighted-grid `argmax(axis=1)` vs `sum(axis=0)` crossed-axis trap, bool/int/`nan` dtype promotion with `sum` vs `nansum`, reversed-sliced view row sums vs `keepdims=True` column mean-centering; verified live against installed numpy 2.5.3 / pandas 3.0.5)
Day 56 — 2026-11-23 — NumPy boolean masking & `np.where`, harder style (Roadmap #45, revisits #5 — boolean-mask read-copy vs mask-assignment write-through, `np.where(condition, x, y)` argument-order trap, elementwise-mask flattening vs per-row-mask shape preservation, `&`/`<`/`>` operator-precedence `ValueError` without parentheses, `np.where` dtype promotion to `float64` when one branch is float; verified live against installed numpy 2.5.3 / pandas 3.0.5)
Day 57 — 2026-11-24 — Pandas Series: creation, index, basic ops, harder style (Roadmap #46, revisits #6 — arithmetic alignment with a duplicate-labeled operand forcing a sorted result index, `np.where` on a Series stripping the index vs `Series.where`'s keep-on-True/replace-on-False convention, `Series.sum()`/`.mean()` default `skipna=True` vs raw-ndarray `nan` propagation after `.to_numpy()`, label-slice inclusive end vs positional-slice exclusive end under Copy-on-Write, boolean-Series-indexer label-set alignment raising `IndexingError` on a partial label mismatch; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 58 — 2026-11-25 — Pandas DataFrame creation from dict/list/np.array, harder style (Roadmap #47, revisits #7 — dict-of-lists equal-length `ValueError` vs list-of-lists row-padding with `NaN`, dict-of-Series construction rejecting a duplicate-labeled Series with `ValueError` vs plain Series `+` tolerating one (Day 57 Q1), `pd.DataFrame(ndarray)`'s default copy vs explicit `copy=False` memory-sharing, dict-of-Series alignment onto the sorted label union rather than any input's original order (Day 8 Q2), scalar broadcasting in a dict vs the list equal-length rule; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 59 — 2026-11-26 — Selection with `.loc` vs `.iloc`, harder style (Roadmap #48, revisits #8 — `.loc` row enlargement with `NaN`-fill/dtype upcast vs `.iloc`'s `IndexError` on an out-of-range position, `.iloc` negative-position indexing vs `.loc` treating a negative number as a literal (missing) label raising `KeyError`, combined row+column `.loc` slicing (label-inclusive) vs `.iloc` slicing (position-exclusive) on Day 58 Q4's sorted `table`, chained `df[mask]['col'] = val` silently failing under Copy-on-Write vs the combined `df.loc[mask, 'col'] = val` writing through, `df.loc[label]['col'] = val` recreating that same chained-assignment trap vs the combined `df.loc[label, 'col'] = val`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 60 — 2026-11-27 — Review day (combining Roadmap #45-48: a dict-of-Series `orders` table's sorted-union row order vs `.iloc`/`.loc` row-wide dtype upcasting, `np.where`/`NaN`-comparison plus `Series.sum()`/`.mean()` `skipna` default vs `.to_numpy()`'s `nan`-propagating reversion, `.loc` row-enlargement upcasting every `int64` column via the reindex step itself vs a dict's scalar-broadcast column staying `int64`, a boolean Series mask passed to `.loc` aligning by label-set (reordered works, partial raises `IndexingError`), duplicate-labeled Series `+` tolerance vs `DataFrame`-from-dict-of-Series rejection vs `.iloc[-1]` negative positional indexing feeding `np.where`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 61 — 2026-11-30 — Boolean filtering on a DataFrame, harder style (Roadmap #49, revisits #9 — `&` binding tighter than comparison operators causing a `TypeError` without per-comparison parentheses, `and`/`or` on a Series raising `ValueError` ("ambiguous truth value") vs the real logic change from swapping `&` for `|`, De Morgan's law trap (`~(a & b)` equals `(~a) | (~b)`, not `(~a) & b`), a `NaN` bonus flipping to `True` under `~(bonus > 2)` per Day 60 Q2's `NaN`-comparison-is-`False` rule, and `&` binding tighter than `|` so an unparenthesized `eng & high | sales` silently drifts from the intended `eng & (high | sales)`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 62 — 2026-12-01 — Adding/dropping columns & rows, harder style (Roadmap #50, revisits #10 — `.assign()` returning a new object vs bracket assignment mutating in place and appending, combined `drop(index=..., columns=...)` raising `KeyError` if any requested label on either axis is missing (even if others are found) vs `errors='ignore'` only skipping the missing ones, `insert()` always returning `None` and mutating vs `.loc` row-enlargement upcasting an `int64` column via `NaN`-fill (Day 59's rule), `drop()`/`pop()`/`del` contrasted on mutation-vs-copy and return type (new object / mutate+return `Series` / mutate+return nothing), `drop(inplace=True)` returning `None` vs `insert()` refusing a duplicate column name with `ValueError` while bracket assignment freely overwrites one; verified live against installed pandas 3.1.2 / numpy 2.5.3)
Day 63 — 2026-12-02 — Handling missing data, harder style (Roadmap #51, revisits #11 — a discarded, non-reassigned `fillna(0)` call leaving the original untouched vs a dict-keyed `fillna` filling each named column with its own value, `dropna(subset=...)`'s default `how='any'` vs an explicit `how='all'` override vs `thresh=` counting non-`NaN`s across every column, `.isna().any(axis=1)` vs `.all(axis=1)` row-wise reduction matching a hand-built `|` mask under `.equals()`, `fillna(method=...)`'s full removal (`TypeError`) vs the standalone `.ffill()`/`.bfill()` replacements, and the verified live surprise that `fillna(inplace=True)` returns the mutated DataFrame itself rather than `None`, breaking the `drop`/`dropna(inplace=True)` → `None` rule Day 62 established; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 64 — 2026-12-03 — Sorting & ranking, harder style (Roadmap #52, revisits #12 — a discarded, non-reassigned `sort_values()` call leaving `staff` untouched vs missing-score rows always sorting to the end regardless of `ascending`'s direction, a list `by=`/`ascending=` pair sorting by `dept` then breaking ties within each group by `score`'s own flag followed by `sort_index()` restoring original row order by label, `rank()`'s default `na_option='keep'` leaving missing entries as `nan` vs `na_option='top'` tying them for the lowest ranks and shifting every real rank up, `rank(method=...)`'s `average`/`min`/`dense`/`first` four-way contrast on a three-way tie, and `sort_values(inplace=True)` returning `None` (the ordinary `drop`/`dropna` rule) rather than `fillna(inplace=True)`'s Day-63 exception, alongside `sort_values(..., ignore_index=True)` discarding original labels for a fresh `RangeIndex`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 65 — 2026-12-04 — Review day (combining Roadmap #49-52: boolean filtering `&`/`|` combined with `isna()`/`dropna()` missing-data checks, `.assign()`-computed totals ranked via `sort_values()` then stripped with `.drop()` without ever touching the original frame, `rank()`'s `na_option='keep'` vs `dropna(subset=...)` vs `na_position='first'` as three different strategies for handling the same missing bonuses, a boolean-filtered copy's independence from the original `staff` under `drop(inplace=True)`, and a closing fillna→filter→sort→drop chain contrasted against an original-table `dropna(inplace=True)`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 66 — 2026-12-07 — GroupBy basics, harder style (Roadmap #53, revisits #13 — `sum`/`mean`/`count` NaN-skipping on a gap-ridden `score` column contrasted with `.size()`'s unconditional per-group row tally, grouping by a column that itself has missing values and watching `dropna=True`'s default silently drop that row before aggregation (single-key and multi-key, where *either* key being `NaN` is enough), and the recurring whole-frame-vs-narrowed-column `TypeError` plus multi-function `.agg()` and `as_index=False` contrast; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 67 — 2026-12-08 — GroupBy with multiple keys & multiple aggregations, harder style (Roadmap #54, revisits #14 — mixing a list of functions with a scalar function in the same `.agg()` dict forcing every output column onto one MultiIndex column structure, an all-missing group showing `sum()` defaulting to `0.0` while `mean()`/`max()` stay `NaN`, how `as_index=False` interacts with that same MultiIndex column structure, `sort=False`'s true first-encountered-order semantics versus the alphabetical default, and the dict-style per-column function choice contrasted with a single shared function list cross-applied to every selected column; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 68 — 2026-12-09 — Merge/join/concat, harder style (Roadmap #55, revisits #15 — `validate='many_to_one'` catching a duplicate-keyed right table with `MergeError` vs a plain merge silently cartesian-expanding each duplicate match, `how='outer'` with `indicator=True` correctly leaving a `NaN`-keyed row and an unmatched right-side row as separate `left_only`/`right_only` entries since missing keys never match each other, `.join()`'s `on=` column-to-index lookup contrasted with its stricter (vs `.merge()`) refusal to silently resolve an overlapping column name without an explicit suffix, `pd.concat()`'s default `axis=0` stacking rows and unioning columns without matching on shared index labels (so a repeated label appears twice) vs `ignore_index=True` fully replacing it with a fresh `RangeIndex`, and `axis=1` concat's label-based (not positional) row alignment under the default `join='outer'` vs the shared-labels-only `join='inner'`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 69 — 2026-12-10 — apply/map/applymap, harder style (Roadmap #56, revisits #16 — `DataFrame.applymap()` fully removed in current pandas (raises `AttributeError`, not just deprecated) vs its elementwise replacement `DataFrame.map()`, `Series.map()`'s dict lookup leaving an unmapped key as `NaN` vs `Series.apply()`'s lambda-coded `.get(d, 0)` fallback, the same function applied via `.apply(axis=0)` (whole columns) vs `axis=1` (whole rows, where an all-missing row's range correctly lands on `NaN`, not `0.0`), a tuple-returning row-wise `.apply()` collapsing into one `object`-dtype column (`ValueError` on a 2-column assignment) vs a `pd.Series`-returning version expanding cleanly into a real multi-column result, and `groupby().apply()` passing a whole group `DataFrame` (letting `.loc`/`idxmax()` work) vs the same function misapplied via plain `Series.apply()` onto bare strings (`AttributeError`); verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 70 — 2026-12-11 — Review day (combining Roadmap #53-56: a duplicate-keyed merge inflating a post-merge `groupby().sum()` vs `validate='many_to_one'` catching it ahead of time, a multi-key `groupby().mean()`'s tuple-indexed result wrongly `.map()`-ed through the original column's own values (all `NaN`) vs correctly mapped through a matching tuple-built `Series`, an outer-merge `indicator` category missing from a hand-built `status_map` dict resolving to `NaN` rather than crashing or guessing, a two-key `groupby().apply()` fallback for an all-missing-score group avoiding `idxmax()`'s `ValueError` on empty data, and closing with `Series.rename(dict)` (relabels the index, unmapped labels untouched) contrasted against `Series.map(dict)` (transforms the values, unmapped values become `NaN`) on the same merge-derived summary; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 71 — 2026-12-14 — String methods via `.str` accessor, harder style (Roadmap #57, revisits #17 — pandas's modern default `'str'` dtype making `.str.contains()` resolve a missing value to `False` rather than the legacy `object`-dtype `NaN`-propagation-plus-`ValueError` pattern, `.str.upper()`'s automatic missing-value skip vs `.map(str.upper)` calling the raw method on the underlying float and raising `TypeError` (not Day 69's `AttributeError`), `.str.extract()` producing an all-`NaN` row (not a partial match, not a dropped row, not an error) when a regex fails to match, `.str.cat()`'s default `NaN`-propagation when either side is missing vs `na_rep` substituting a placeholder for only the missing side, and `.str.replace()`'s `regex=True` default turning a bare `.` into "match any character" vs `regex=False`'s literal match; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 72 — 2026-12-15 — Datetime handling, harder style (Roadmap #58, revisits #18 — `pd.to_datetime()`'s `errors='raise'` default raising `ValueError` on a genuinely malformed date string (vs `None` becoming `NaT` with no error regardless), `errors='coerce'` fixing only the truly bad value; `.dt.year`/`.dt.day_name()` upcasting to `float64`/`NaN` or the modern `'str'` dtype rather than erroring or keeping an int/object dtype on `NaT` rows; `.groupby(...year)` only emitting labels present in the data vs `.resample('YE')` manufacturing a full calendar grid with `NaN` for empty periods; `Timestamp` subtraction propagating `NaT` into a `Timedelta` Series (not raising) with `.dt.days` upcasting the same way as `.dt.year`; and `groupby().mean()` on a datetime column skipping `NaT` plus a plain date-shaped string auto-parsing against a datetime column where `NaT` rows simply compare `False`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 73 — 2026-12-16 — Pivot tables & pd.crosstab, harder style (Roadmap #59, revisits #19 — `pivot_table`'s default `dropna=True` dropping a resulting column that is entirely `NaN` (vs `aggfunc='mean'` separately skipping `NaN` input values); `crosstab` plain counts vs `normalize='index'` rescaling each row to sum to 1 (not the grand total); `fill_value` only patching cells with zero contributing rows, not cells whose value happened to come from skipped `NaN`s; a list of aggfuncs producing MultiIndex columns where `count` tallies non-null values, not group size; and `margins=True`/`margins_name=` only totaling rows already present in the table, never resurrecting a row dropped earlier for a missing `NaN` group key; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 74 — 2026-12-17 — Reshaping: melt/pivot/stack/unstack, harder style (Roadmap #60, revisits #20 — `.melt()` always resetting to a fresh `RangeIndex` and stacking each `value_var` as one full block rather than interleaving or dropping `NaN` rows; plain `.pivot()` raising `ValueError` on a duplicate `(index, columns)` combination since it has no `aggfunc` to fall back on, contrasted with `pivot_table`'s automatic aggregation; `.unstack()` having no `pivot_table`-style `dropna=True` column-pruning, keeping an all-`NaN` column and sorting the unstacked level's values; omitting `.melt()`'s `value_vars` silently upcasting a mixed string/float `value` column to `object` rather than coercing or stringifying; and `.stack()`'s default last-level target leaving a `mean`/`count` MultiIndex-column pivot's dtypes untouched vs explicitly stacking the outer `level=0` forcing an `int64`→`float64` upcast when `count` merges into the same column as `mean`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 75 — 2026-12-18 — Review day (combining Roadmap #57-60: a tag's failed `.str.extract()` regex match vs a malformed date's `pd.to_datetime(errors='coerce')` failure flagging different staffers despite both producing a missing marker; a `.dt.year`-derived `hire_year` feeding `pivot_table`'s missing-group-key row drop plus its all-`NaN`-column `dropna=True` rule; the same `hire_year` crosstab contrasting `normalize='columns'` against Day 73's `normalize='index'`; a mixed float/string `.melt()` column's `object` upcast meeting `.str.upper()`'s silent per-element skip of non-string values; and `margins=True` combined with `normalize='columns'` rescaling the `All` total itself rather than leaving it a raw headcount; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 76 — 2026-12-21 — MultiIndex basics, harder style (Roadmap #61, revisits #21 — an unsorted `dept`/`region` `MultiIndex` raising `UnsortedIndexError` on a tuple range-slice vs working after `sort_index()`; `.xs(level=..., drop_level=False)` keeping a fixed level visible vs the default `True` collapsing it, on the same `groupby(['dept','region'])` mean from Day 26; a dict-of-lists `.agg()` call's 2-level column `MultiIndex` (Day 67's structure, now on columns) where a full tuple key selects correctly but the partial outer-level-only `g2['mean']` raises `KeyError`; `pd.concat(..., keys=[...])` leaving its new outer level unnamed (`None`) even though its values mirror the existing `dept` column; and that same unnamed level being matched by `get_level_values(0)`/position but not by `get_level_values('dept')`/name, contrasted with plain `combined['eng']` column-indexing failing outright; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 77 — 2026-12-22 — Window functions, harder style (Roadmap #62, revisits #22 — `.rolling(window=2)`'s default `min_periods` counting *non-null values* rather than raw rows, so a window straddling a `NaN` stays `NaN` even with two rows present; `min_periods=1` then skipping an in-window `NaN` the same way `Series.mean()` does, rather than only rescuing the series' leading edge; `groupby('dept')['score'].diff()` as a transform preserving `staff`'s original row order, with the missing-group-key drop rule (Days 73-76) correctly *not* firing since `dept` itself has no `NaN`s (unlike `region`); plain `.diff()` leaking a value across a `pd.concat(keys=[...])`'d `MultiIndex` boundary (Day 76 Q4's `combined` table) vs `groupby(level=0).diff()` correctly resetting at each group; and `.shift()` following raw row position rather than a `hire_date` column's meaning, only becoming chronologically correct after `sort_values('hd')`, with `NaT` sorting last by default; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 78 — 2026-12-23 — Categorical dtype & memory/perf implications, harder style (Roadmap #63, revisits #23 — `astype('category')` excluding a missing value from `.cat.categories` entirely (tracked instead via the `-1` codes sentinel) while `groupby()` still drops that row under the same missing-group-key rule as Days 73-77; `pd.cut()`'s ordered-categorical tiers sorting by bin rank rather than alphabetically, with a missing tier landing last via `sort_values()`'s default `na_position='last'`, mirroring Day 77 Q5's `NaT` behavior; boolean filtering leaving a categorical column's unused categories intact, so the modern `groupby(observed=True)` default silently omits them while explicit `observed=False` reinstates them as `NaN`-valued groups; `memory_usage(deep=True)` showing `category` dtype shrinking memory for the low-cardinality `dept` column but costing slightly more than plain `object` dtype for the all-unique `tag` column, since there's no repetition to amortize the codes/categories overhead; and assigning an undefined category raising `TypeError` until `.cat.add_categories()` appends (not reorders) the new category, after which the column stays `category` dtype and the assignment succeeds; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 79 — 2026-12-24 — Combining NumPy + pandas, harder style (Roadmap #64, revisits #24 — `.to_numpy()` on two already-same-dtype (`float64`) columns staying `float64` despite missing values, since `NaN` doesn't force the `object` upcast Day 29 Q1 taught for genuinely mixed dtypes; `.to_numpy()` on a categorical resolving the `-1` missing-value sentinel (Day 78 Q1) back into a real float `NaN` rather than a literal `'nan'` string; `np.sqrt` dispatching cleanly through pandas' ufunc protocol on a numeric column (NaN propagates, no error) but raising `TypeError` on a non-numeric ordered-categorical column, since dispatch still requires the dtype itself to support the operation; a mixed-dtype two-column `.to_numpy()` slice forcing a fresh `object` allocation that can't share memory with `staff` (so mutating it is harmless) contrasted with a single homogeneous-dtype column's `copy=False` extraction sharing memory and being marked read-only (Day 29 Q4, the opposite case); and `np.add` on two Series with only *partially* overlapping labels aligning on the union of both label sets rather than reordering the same set (Day 76 Q4), leaving unmatched labels as `NaN`; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 80 — 2026-12-25 — Review day (combining Roadmap #61-64, Cycle 3: `groupby(level=0).rolling()` on Day 76 Q4's MultiIndexed `combined` table prepending a brand-new outer level rather than reusing level 0, with `min_periods=1` still skipping in-window `NaN`s per Day 77 Q2's rule; an ordered-categorical `tier` sort (Day 78 Q2) feeding `.diff()` in rank order rather than name/chronological order, with `.diff()` never reaching past an immediately-`NaN` neighbor to find the last real value; a fresh ordered `level` categorical (`junior`<`senior`<`lead`) losing its rank metadata the moment `.to_numpy()` converts it to a plain `object` array, so `np.sort()` on that array falls back to alphabetical order instead; `np.sqrt` dispatch preserving `combined`'s full 2-level `MultiIndex` (Day 76 Q4) the same way it preserves a flat `Index`, versus `.to_numpy()` called first discarding it into a bare `ndarray` with no index at all; and `sort_index()` on a `MultiIndex` built from that same ordered `level` column sorting lexically on the outer `dept` level but by categorical rank, not alphabetically, on the inner `level` level; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 81 — 2026-12-28 — Performance: vectorization vs `.apply()`/`.iterrows()`, harder style (Roadmap #65, revisits #25 — a `category`+`float64` row forced into `.iterrows()`'s usual `object` upcast, with the categorical value resolving to its plain string label rather than its `Categorical` wrapper or raw code (Day 78/79's resolution rule now applied inside `.iterrows()`); `.items()`'s column-iteration semantics mistaken for a faster `.iterrows()` synonym; `.iterrows()` never filling or converting an already-missing value during its `object` upcast, matching Day 79 Q1's `.to_numpy()` rule; writing through `staff.loc[idx, col] = ...` inside an `.iterrows()` loop (using the row's own index label, not the row copy) actually succeeding, unlike Day 31 Q1's direct-row-mutation trap; and a closing chained-indexing vs single-step vectorized `.loc[mask, col] = ...` contrast, with the chained version now correctly shown raising a live `ChainedAssignmentError` warning rather than silently/wordlessly failing; verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 82 — 2026-12-29 — Multi-step chained operations: filter→groupby→agg→sort, harder style (Roadmap #66, revisits #26 — a `.notna()` filter that genuinely keeps a row, only for the very next `groupby()` step to silently drop it anyway because its *group key* (not its filtered value) is `NaN`, per Day 66's `dropna=True` default; a two-column, two-function `.agg()` building a real `MultiIndex` on the *columns* this time (Day 67's trick), requiring a tuple to `sort_values()` by one of them; a single-column `groupby()[...].sum()` collapsing to a `Series` partway through a chain, whose `.sort_values()` has no `by=` parameter at all (Day 81's shape-changed-mid-chain lesson, now hitting a `TypeError` instead of a silent no-op); `&` binding tighter than `>`/`<` in an unparenthesized two-condition filter, raising `TypeError` on the inner `int & float64-Series` step before any filtering/grouping ever runs (Day 11's parentheses rule); and a closing two-key `groupby()+reset_index()+sort_values(by=[...], ascending=[...])` chain where a mismatched list length between `by=` and `ascending=` raises `ValueError` rather than reusing or padding the shorter list (Day 64's matched-length rule); verified live against installed pandas 3.0.5 / numpy 2.5.3)
Day 83 — 2026-12-30 — `pivot_table` with custom `aggfunc` and multiple value columns, harder style (Roadmap #67, revisits #27 — a list passed to `values=` alphabetizing the result's flat columns regardless of the order the list itself was written in; adding a list `aggfunc=` on top nesting the column `MultiIndex` as `(function, value)` — the opposite order from Day 82 Q2's `groupby(...)[cols].agg(list)`, which nests `(value, function)` — while still alphabetizing the inner value-column level; a dict `aggfunc=` mapping each value column to its own function by key name regardless of the dict's written key order, with the output columns still alphabetized the same as a plain list; `fill_value` never resurrecting a column Day 73's `dropna=True` default already dropped for being entirely `NaN`, since the drop happens first and `fill_value` only patches cells inside what survives; and plain `.pivot()` raising `ValueError` on `dept`'s non-unique rows (it only reshapes, never aggregates) immediately followed by `pivot_table` handling the same duplicates cleanly via its `aggfunc=`; verified live against installed pandas 3.0.5 / numpy 2.5.3)

## Roadmap — Cycle 1 (fundamentals, one topic builds on the last)

1. NumPy array creation & dtypes (`np.array`, `.dtype`, `.shape`, `.ndim`)
2. NumPy indexing & slicing (basic + fancy indexing, negative indices)
3. NumPy vectorized ops & broadcasting
4. NumPy aggregations (`sum`, `mean`, `min`/`max`, `axis=` parameter)
5. NumPy boolean masking & `np.where`
6. Pandas Series: creation, index, basic ops
7. Pandas DataFrame: creation from dict/list/np.array
8. Selection with `.loc` vs `.iloc`
9. Boolean filtering on a DataFrame (incl. combining conditions with `&`/`|`)
10. Adding/dropping columns & rows (`assign`, `drop`, `insert`)
11. Handling missing data (`isna`, `fillna`, `dropna`)
12. Sorting & ranking (`sort_values`, `sort_index`, `rank`)
13. GroupBy basics (`groupby().agg()/sum()/mean()`)
14. GroupBy with multiple keys & multiple aggregations
15. Merge/join/concat — differences and when to use each
16. `apply` / `map` / `applymap` and why to avoid them when a vectorized op exists
17. String methods via `.str` accessor
18. Datetime handling (`pd.to_datetime`, `.dt` accessor, resampling)
19. Pivot tables & `pd.crosstab`
20. Reshaping: `melt`, `pivot`, `stack`/`unstack`
21. MultiIndex basics
22. Window functions: `rolling`, `expanding`, `.shift()`, `.diff()`
23. Categorical dtype & memory/perf implications
24. Combining NumPy + pandas (`.to_numpy()`, applying ufuncs to a DataFrame)
25. Performance: vectorization vs `.apply()` vs `.iterrows()` (why iterrows is a trap)

## Roadmap — Cycle 2: harder synthesis (loops back here after topic 25)

26. Multi-step chained operations (filter → groupby → agg → sort in one chain)
27. `pivot_table` with custom `aggfunc` and multiple value columns
28. Advanced boolean indexing with `.isin()`, `~`, `.query()`
29. Merging with mismatched keys, `indicator=True`, validating merge cardinality
30. `groupby().transform()` vs `.agg()` vs `.apply()` — when each is required
31. Handling duplicate data (`duplicated`, `drop_duplicates`, subset logic)
32. Memory/dtype optimization (`downcast`, `category`, `astype`)
33. NumPy broadcasting edge cases & shape mismatches
34. NumPy linear algebra basics (`np.dot`, `@`, `np.linalg`)
35. Custom `.agg()` with named aggregations (`pd.NamedAgg`)
36. Time series resampling + rolling combined
37. Working with JSON/nested structures via `json_normalize`
38. Method chaining style vs step-by-step (readability/perf tradeoffs)
39. Common gotchas: `SettingWithCopyWarning`, views vs copies
40. Mixed review / "debug this snippet" style questions drawing on anything above

## Roadmap — Cycle 3: same 40 concepts, harder style only (topics 41-80 map 1:1 onto Cycle 1 + Cycle 2's topics 1-40 above)

**Style rule for all of Cycle 3:** every question is "spot the bug in this snippet" or "predict the exact output of this code" — never "which command does X" or a bare definitional question. Reuse the same concepts with gnarlier, more realistic code (interactions between methods, real edge cases) rather than new topics, and never reuse a Cycle 1/2 question's exact scenario verbatim.

41. NumPy array creation & dtypes (revisits Topic 1)
42. NumPy indexing & slicing (revisits Topic 2)
43. NumPy vectorized ops & broadcasting (revisits Topic 3)
44. NumPy aggregations (revisits Topic 4)
45. NumPy boolean masking & `np.where` (revisits Topic 5)
46. Pandas Series: creation, index, basic ops (revisits Topic 6)
47. Pandas DataFrame creation from dict/list/np.array (revisits Topic 7)
48. Selection with `.loc` vs `.iloc` (revisits Topic 8)
49. Boolean filtering on a DataFrame (revisits Topic 9)
50. Adding/dropping columns & rows (revisits Topic 10)
51. Handling missing data (revisits Topic 11)
52. Sorting & ranking (revisits Topic 12)
53. GroupBy basics (revisits Topic 13)
54. GroupBy multiple keys & aggregations (revisits Topic 14)
55. Merge/join/concat (revisits Topic 15)
56. `apply`/`map`/`applymap` (revisits Topic 16)
57. String methods via `.str` (revisits Topic 17)
58. Datetime handling (revisits Topic 18)
59. Pivot tables & `pd.crosstab` (revisits Topic 19)
60. Reshaping: `melt`/`pivot`/`stack`/`unstack` (revisits Topic 20)
61. MultiIndex basics (revisits Topic 21)
62. Window functions (revisits Topic 22)
63. Categorical dtype (revisits Topic 23)
64. Combining NumPy + pandas (revisits Topic 24)
65. Performance: vectorization vs `.apply()` vs `.iterrows()` (revisits Topic 25)
66. Multi-step chained operations (revisits Topic 26)
67. `pivot_table` with custom `aggfunc` (revisits Topic 27)
68. Advanced boolean indexing `.isin()`/`~`/`.query()` (revisits Topic 28)
69. Merge mismatched keys/`indicator=True`/`validate=` (revisits Topic 29)
70. `groupby().transform()` vs `.agg()` vs `.apply()` (revisits Topic 30)
71. Duplicate data handling (revisits Topic 31)
72. Memory/dtype optimization (revisits Topic 32)
73. NumPy broadcasting edge cases (revisits Topic 33)
74. NumPy linear algebra basics (revisits Topic 34)
75. Named aggregations `pd.NamedAgg` (revisits Topic 35)
76. Time series resampling + rolling (revisits Topic 36)
77. JSON/nested structures via `json_normalize` (revisits Topic 37)
78. Method chaining style vs step-by-step (revisits Topic 38)
79. Common gotchas: views vs copies (revisits Topic 39)
80. Mixed review drawing on anything above, "spot the bug" style (revisits Topic 40)

After topic 80, start a **Cycle 4** — write new topics/entries here as that cycle is planned, don't just silently reuse Cycle 1/2/3 questions verbatim.
