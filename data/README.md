# data — 통념 대 원문과 연대표 · Received views and the timeline

「원전으로 읽는 지식재산 제도사」 첫 면이 쓰는 자료다. 둘 다 UTF-8 CSV(BOM 없음)다.

The data used by the first page of *Intellectual Property in the Original*. Both files are UTF-8 CSV (no BOM).

## `myths.csv` — 통념 대 원문 · Received views and the text

각 면의 「통념 대 원문」 상자를 한데 모은 것이다. 한 행이 통념 하나다(21행). · The boxes "Received view and the text" from every page, one row per received view (21 rows).

| 열 · Column | 뜻 · Meaning |
|---|---|
| `order` | 면의 번호(원전의 날짜 순, 1~9) · Number of the page (in the order of the texts' dates, 1–9) |
| `page` | 면의 주소 이름(예: `venice-1474` → `/ko/venice-1474`) · Page slug (e.g. `venice-1474` → `/en/venice-1474`) |
| `no` | 그 면 상자 안의 번호 · Number within the page's box |
| `myth_ko` · `myth_en` | 통념(한·영) · The received view (Korean, English) |
| `so_ko` · `so_en` | 그 면이 원문을 읽고 내린 결론(「그래서」 문단, 한·영) · The conclusion the page reaches from the text (its "So" paragraph; Korean, English) |
| `ko_line` · `en_line` | 그 결론이 원고(`ko/{page}.md`·`en/{page}.md`, 이 저장소에는 없음)에서 놓인 줄 번호 · Line of the conclusion in the page's source text (not in this repository) |

판정 기호(맞다·틀리다)는 두지 않았다. 결론은 각 면의 문장으로 읽는다. · There are no verdict symbols; the conclusion is read in each page's own words.

## `timeline.csv` — 연대표 · Timeline

첫 면 연대표의 자료다(17행). · The data of the first page's timeline (17 rows).

| 열 · Column | 뜻 · Meaning |
|---|---|
| `kind` | `original`(원전의 날짜, 11행) 또는 `edition`(이 사이트가 읽은 판이 나온 해, 6행) · `original` (date of the text, 11 rows) or `edition` (year the edition read was published, 6 rows) |
| `page` | 그 행이 속한 면 · The page the row belongs to |
| `year` | 연대표에 찍는 해 · Year plotted |
| `date` | 날짜(`YYYY-MM-DD`. 프랑스 법령은 면이 함께 적는 두 날짜를 `=` 로 잇는다. 그 관계는 해당 면에 있다. 모르는 자리는 비움) · Date (`YYYY-MM-DD`. For the French laws, the two dates the page gives are joined by `=`; the page explains how they relate. Blank where not known) |
| `label_ko` · `label_en` | 연대표의 이름표(한·영) · Label (Korean, English) |
| `basis` | 그 날짜·해의 근거(판면·표제면 등, 한국어) · Basis for the date or year (page, title page, etc.; in Korean) |

두 면이 같은 판을 읽은 경우 `edition` 행은 앞 면에만 있다. 1474년 의결은 필사 원본에서 읽어 `edition` 행이 없다. · Where two pages use the same edition, the `edition` row is on the first of them only; the act of 1474 was read from the manuscript and has no `edition` row.

## 라이선스 · License

CC BY-NC 4.0 — 저장소의 `LICENSE.md` 참조 · See `LICENSE.md` in the repository.
