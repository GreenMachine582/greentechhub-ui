[← Back to README](../README.md)

# 🧱 Component Catalogue

All macros are prefixed `gth-` and are the only public surface consumers should touch — see [docs/architecture.md](architecture.md#public-api-vs-implementation-details) for why.

| Macro | Purpose |
|---|---|
| `gth-page-header` | Title + breadcrumb + action-button slot, top of every page |
| `gth-card` | Standard bordered content container |
| `gth-stat-card` | Dashboard KPI tile (label, value, delta, icon) |
| `gth-table` | Table shell + body with a built-in empty state; the `<tbody>` can be swapped by an HTMX partial (filter/sort controls are the consumer's own — headers render as plain text) |
| `gth-form` | Form wrapper with consistent label/validation-error layout; `gth_form_field` adds prefix/suffix add-ons, a character counter and textarea (v0.11) |
| `gth-modal` | Generic modal, focus-trapped (see [docs/accessibility.md](accessibility.md)); server-rendered whole into `#gth-modal-host` for HTMX flows (v0.7) |
| `gth-confirm-delete` / `gth-danger-modal` | Pre-built destructive-action confirmation modal |
| `gth-toast` | Toasts over `HX-Trigger` (`greentechhub_ui.toast()`) and server-side `flashes` in one markup: kinds, title, icon, action link, duration/sticky, surface or solid (v0.8 look) |
| `gth-alert` | The toast card as inline page content — form/result errors, setup notices; no close button (v0.14) |
| `gth-back-to-top` | Floating "back to top" button past a scroll threshold (v0.8) |
| `gth-pagination` | Renders page controls from `greentechhub-core`'s pagination envelope |
| `gth-table-load-more` | Trailing "load more" row for tables — `gth-pagination`'s `<tr>` sibling (v0.7) |
| `gth-busy-button` | Button for long-running requests: disabled + spinner while in flight, optional "started" toast (v0.7); or a form's submit button (v0.14) |
| `gth-combobox` | Server-backed searchable single-select ("autocomplete") (v0.7) |
| `gth-segmented` | Radio choices for 2–4 mutually exclusive options (v0.7): a brand-green "track" with the checked option as a raised thumb, or the joined Bootstrap button group when options carry a `style` (v0.12); help text and errors (v0.12) |
| `gth-copy-button` | Copy-to-clipboard button for a field's value, an element's text or a literal string, with a "Copied" tick and a Ctrl+C fallback; `gth_form_field(copy=True)` (v0.20) |
| `gth-field-group` | A `<fieldset>` of form fields with its title as the `<legend>` and an optional description; a divider between consecutive groups (v0.20) |
| `gth-select` | Labelled native `<select>` with the form-field help/error layout (v0.12); `hide_label` for filter bars (v0.14); an `id` prefix for two same-named fields on a page (v0.15) |
| `gth-setting-field` / `gth-settings-section` | Renders `greentechhub-core` setting definitions: each type picks its widget, grouped into a titled section with an optional form (v0.12); two-column rows, `gth_setting_row` (v0.20) |
| `gth-data-table` | Table whose navigation is config: `TableState(mode="pages"\|"load_more"\|"infinite"\|"none")`, plus sortable headers — one template for the page and every partial (v0.7); bulk selection with a sticky action bar, column visibility and density, CSV export link (v0.11) |
| `gth-table-filter` | Debounced search box + filter-control slot that re-requests a `gth-data-table` from page 1 (v0.7) |
| `gth-skeleton` | Loading placeholders — lines, or table rows (v0.7) |
| `gth-badge` | Status pill with good/bad/warn/info/neutral/brand tones, contrast-safe in both modes (v0.7) |
| `gth-tabs` | Bootstrap tabs; panes static (`{% call(key) %}`) or htmx-loaded once on first show (v0.7) |
| `gth-multiselect` | Searchable multi-select with removable chips; tags mode for free text (v0.7) |
| `gth-record-picker` | Field that opens a floating, searchable, sortable, paged table to pick one record (v0.7) |
| `gth-alert-banner` | Site-wide maintenance/degraded-service strip above the navbar (`site_banners`), dismissal remembered per message (v0.13) |
| `gth-progress` | Progress bar (task) or meter (level) with an accessible value, auto warn/bad tones for meters, and self-polling live progress (v0.13) |
| `gth-description-list` | Key/value details for record pages: escaped values or trusted markup, "—" for empty, 1–4 columns that stack on phones (v0.13) |
| `gth-action-menu` | Row actions as icon buttons and/or a "⋯" dropdown, `inline` choosing how many lead as icons (v0.13) |
| `gth-chips` / `gth-switch` | Multi-select filter pills (with a hover tint, like `gth-segmented`'s options); brand-colored on/off switch (v0.7), both on the shared brand accent (v0.12, see [docs/theming.md](theming.md)); the switch takes errors and an `off_value` (v0.12) |
| `gth-date-range` | From/To date inputs plus Today / This month / This FY / Last FY preset chips (v0.11) |
| `gth-file-drop` | Drop zone over a real file input: accept/size hint, per-file errors, htmx upload progress (v0.11) |
| `gth-empty-state` | "Nothing here yet" placeholder for empty tables/lists |
| `gth-sidebar` / `gth-navbar` | Renders `nav_items` (built-in + consumer-registered, see [docs/extensibility.md](extensibility.md)), permission-filtered per request against `current_user`/`granted` (v0.12). `gth-navbar` shows a user menu when signed in (v0.12). `gth-sidebar` (v0.8): nested groups along the active trail, filter, icon rail, drawer on phones — `app.html`'s `layout="sidebar"` |
| `gth-command-palette` | Ctrl/⌘+K quick navigation over every nav item, optional server search (v0.8) |
| `gth-tree` | APG tree view: keyboard, lazy children, single or tri-state selection, detail pane (v0.8) |

## Shipped signatures (v0.1)

```jinja
{# page_header.html — breadcrumbs param folds in what would've been a separate
   gth-breadcrumbs macro (last entry is always the current/non-link page,
   aria-current="page"); action slot via {% call %} is optional — unlike
   gth-card/gth-table's mandatory body slot, most pages have no action button #}
gth_page_header(title, subtitle=None, breadcrumbs=None, header_class="")
```

## Shipped signatures (v0.2)

The table above describes intent; these are the actual macro signatures as implemented, each in its own file under `components/`:

```jinja
{# card.html — body via {% call %} #}
gth_card(title=None, footer=None, card_class="", body_class="")

{# stat_card.html #}
gth_stat_card(label, value, delta=None, delta_tone="neutral", value_tone="neutral", icon=None, card_class="",
              chart=None)
{# label/value/delta are trusted HTML (| safe) — same trust model as gth-card's
   title/footer. delta_tone/value_tone are "good"|"bad"|"neutral" — deliberately
   not sign-inferred, since "lower is better" is a per-consumer judgment call.
   chart (v0.17): trusted HTML under the value, typically a gth_sparkline. #}
gth_stat_grid(cards, cols=4, grid_class="mb-3")   {# v0.16 #}
{# cards: dicts of gth_stat_card's kwargs, in a row g-3 grid: two per row on phones,
   `cols` (1, 2, 3, 4 or 6) from md up. #}

{# charts.html (v0.17) — server-rendered SVG, no JS. Marks are currentColor, toned by
   theme tokens: tone="primary"|"good"|"bad"|"neutral", "signed" (bars: green ≥ 0, red
   below) or "trend" (sparkline: green if it ends at or above its start). items are
   {"label", "value"} dicts or (label, value) pairs; numbers in axis labels, tooltips and
   summaries are formatted from prefix/suffix/places ("$1,250"), since the macros can't
   assume an app's money filter is installed. #}
gth_sparkline(values, label=None, tone="primary", width=96, height=28, fill=True,
              prefix="", suffix="", places=0, sparkline_class="")
{# a fixed-size trend line (px) for a stat card's chart= or a table cell: role="img",
   aria-label "Label: from $10 to $14, low $9, high $15". #}
gth_bar_chart(items, label, tone="primary", height=180, prefix="", suffix="", places=0,
              columns=("Label", "Value"), show_label=True, max_x_labels=6, chart_class="")
gth_line_chart(items, label, tone="primary", height=180, prefix="", suffix="", places=0,
               zero=True, fill=True, columns=("Label", "Value"), show_label=True,
               max_x_labels=6, chart_class="")
{# a <figure>: figcaption = label (show_label=False keeps it for screen readers only),
   an aria-hidden plot as wide as its container with y labels for the top, zero and
   bottom, at most max_x_labels x labels, and a visually hidden data table (columns
   are its headers). Bars start at zero and carry <title> tooltips; a line chart keeps
   zero on the axis unless zero=False, and fill shades under the line. #}

{# embed_card.html (v0.17) — the frame's behaviour in static/js/embed-card.js (embed_card_js_url) #}
gth_embed_card(src, title, height=360, theme_param="theme", timeout=15, open_label="Open",
               empty_message="Not configured yet.", card_class="")
{# An iframe card (e.g. a Grafana panel): the header has the title and an open-in-a-new-tab
   link. embed-card.js loads the frame when the card scrolls into view, adds the page's
   theme as `theme_param`=light|dark (Grafana's `theme`; None to leave src alone) and
   reloads it when the theme changes. A loading state shows until the frame's load event,
   and an error state with a new-tab link if none comes within `timeout` seconds (a late
   load clears it). A site that refuses framing still fires load with the browser's own
   error page, so only unreachable or slow sources reach the error state. No src: the
   card shows empty_message, a slot for a panel not set up yet. Without the script, a
   <noscript> frame loads src unthemed. #}

{# table.html — two composable macros, not one, so a table can be split across
   a full-page render and an HTMX partial that only swaps the <tbody> #}
gth_table(headers, table_class="", tbody_id=None)          {# shell: <table><thead>+<tbody>, body via {% call %} #}
gth_table_body(rows, empty_message="Nothing here yet.", colspan=1)  {# tbody rows via {% call(row) %}; renders gth_empty_state automatically when rows is empty #}

{# empty_state.html — optional {% call %} action-slot (e.g. a retry button) #}
{# icon: a Bootstrap icon name without the "bi-" prefix, e.g. "lock" #}
gth_empty_state(message, icon=None, empty_class="")

{# pagination.html — matches an HTMX "load more" pattern: hx-target="closest .gth-pagination",
   hx-swap="outerHTML" are fixed, not parameterized. The response replaces the whole wrapper,
   so the next page lands beside the earlier ones rather than inside the centred div #}
gth_pagination(next_url, label="Load more", wrapper_class="text-center py-2")
```

## Shipped signatures (v0.3a)

```jinja
{# form.html — two macros, mirroring table.html's shell+piece pattern #}
gth_form(action, method="post", error=None, error_heading="Please fix the errors below", form_class="")
gth_form_field(name, label, value=None, type="text", step=None, min=None, max=None,
                errors=None, help_text=None, field_class="mb-3", input_attrs=None)
{# id/for/aria-describedby get a gth-field- prefix; name stays unprefixed so
   FastAPI's Form(...) (or equivalent) still binds by name. input_attrs is a
   plain-dict escape hatch for anything not modeled as a named param. #}
gth_csrf_field(token=None, name="csrf_token")
{# v0.15: a hidden CSRF field for a plain form, nothing without a token. Pass
   the token in: gth_csrf_field(csrf_token|default(none)). Every auth page
   (sign-in, sign-up, forgot and reset password, resend confirmation) does, so
   a csrf_token in their context is posted with the form; csrf_field_name
   renames the field. htmx requests carry a token in the page's hx-headers. #}

{# toast.py (Python, not a template) #}
greentechhub_ui.toast(message: str, kind: str = "success") -> str
{# Builds an HX-Trigger header value that fires the client showToast event —
   see static/js/toast.js (loaded via the toast_js_url global, same pattern
   as theme_css_url/icons_css_url) and the #gth-toast-container div app.html
   already provides. #}

{# toast.html — renders the OTHER delivery mechanism: a static `flashes` list
   (from the template context contract) as dismissible Bootstrap toasts.
   Rendering only — flash production/storage (session wiring, a Django
   messages adapter, etc.) is owned by the framework adapter
   (greentechhub_fastapi.flash / a Django messages bridge), not
   greentechhub-core, which only owns the FlashMessage value type. #}
gth_toast_flashes(flashes)
{# flashes: list of {message, kind} dicts or greentechhub_core.types.FlashMessage
   instances — the same shape toast() produces; f.kind/f.message use Jinja
   attribute lookup, so both render identically with no conversion #}
```

## Shipped signatures (v0.4)

```jinja
{# navigation.py (Python, not a template) #}
greentechhub_ui.navigation.build_nav_items(custom_items, current_user=<unset>, built_in_items=None,
                                           granted=None) -> list[NavItem]
{# The "built-in + consumer-registered" merge the gth-sidebar/gth-navbar row
   above promises. built_in_items defaults to DEFAULT_NAV_ITEMS (empty today).
   Built-ins are placed before custom_items. Without current_user (the usual
   startup call for install()'s global nav_items) nothing is filtered: since
   v0.12 app.html filters per request (the nav_visible global). Passing
   current_user (even None) filters here via filter_by_scope, as before. A
   future addition to DEFAULT_NAV_ITEMS becomes visible to every consumer
   through this helper without any of them changing their own code. #}
```

## Shipped signatures (v0.6)

```jinja
{# modal.html — built against Bootstrap's own native Modal JS (already vendored);
   focus-trap and runtime aria-modal/aria-hidden toggling come free from that JS,
   this macro only wires the static markup + aria-labelledby. Body via {% call %} #}
gth_modal(id, title, size=None, static_backdrop=False)
{# size: None|"sm"|"lg"|"xl" -> modal-{{ size }}. static_backdrop only blocks
   backdrop-click-to-close (data-bs-backdrop="static") - Esc still closes,
   that's a separate Bootstrap option (data-bs-keyboard), deliberately untouched #}

{# confirm_delete.html — gth_modal + a danger button wired with hx-delete/hx-target.
   Deliberately no hx-confirm: the modal itself is the confirmation step #}
gth_confirm_delete(id, target_url, item_label, hx_target=None)
```

### Form actions and modal forms (v0.16)

```jinja
{# form.html #}
gth_form_actions(submit_label="Save", cancel=True, busy_label=None, submit_class="btn-primary",
                 cancel_label="Cancel", submit_type="submit", submit_attrs=None, actions_class="")
{# The right-aligned Cancel + submit row. cancel: True closes the enclosing modal, a URL is a
   link back, False leaves it out. busy_label: a gth_busy_button(submit=True) instead (the form
   needs hx-disabled-elt="find button[type=submit]"). submit_type/submit_attrs: e.g. "button"
   with {"hx-delete": url}, as gth_confirm_delete uses it; None values are left out. #}
gth_modal_form(id, title, action, size=None, submit_label="Save", busy_label=None, error=None,
               form_only=False, static_backdrop=False)
{# gth_modal + gth_form (hx-post=action, hx-target="this", hx-swap="outerHTML") + the call
   body's fields + gth_form_actions. form_only=True renders just the form, for the 422
   response that re-renders it inside the open modal. #}
```

One template serves both the modal and its error re-render:

```jinja
{# _stock_form.html #}
{% call gth_modal_form("stock-modal", "Edit stock" if stock else "New stock", action,
                       form_only=form_only, error=error) %}
  {{ gth_form_field("name", "Name", value=values.get("name"), errors=errors.get("name")) }}
{% endcall %}
```

The route renders it with `form_only=False` to open the modal and `form_only=True` with `status_code=422` when
validation fails.

## Shipped signatures (v0.7)

Extracted from PyFinBot's Stocks/Transactions pages. Each JS-backed piece is a vanilla script under `static/js/`, loaded through its own `*_js_url` global ([docs/contract.md](contract.md#static-asset-globals)); `shell_globals()` sets all of them.

```jinja
{# Modal host — app.html now renders <div id="gth-modal-host">. hx-get a
   route that returns a whole gth_modal / gth_confirm_delete into it
   (hx-target="#gth-modal-host"); modal-host.js (modal_host_js_url) shows it.
   A response closes it by firing the closeModal event:
   greentechhub_ui.toast("Saved", events=["closeModal"]) #}

{# table.html #}
gth_table_load_more(next_url, label="Load more", colspan=99, total=None)
{# Last thing in a gth_table_body partial. Replaces its own <tr>
   (hx-target="closest tr") with the next page's rows. Renders nothing when
   next_url is None. Pair with greentechhub_fastapi.query.next_page_url. #}

{# busy_button.html #}
gth_busy_button(label, busy_label, hx_attrs=None, icon=None, btn_class="btn-outline-secondary", start_toast=None,
                submit=False)
{# hx_attrs: dict of hx-* attributes. Disabled (hx-disabled-elt="this") with
   busy_label + spinner while the request runs; start_toast pops at once
   (toast.js, data-gth-start-toast). Busy styling keys on :disabled, not
   .htmx-request — see theme.css for the htmx 1.9.10 bug that forced it (htmx 2 fixed it).
   Still guard the action server-side: this only stops double-clicks in one tab.
   submit=True (v0.14): a form's submit button. The form sends the request, so
   the form disables the button — give it hx-disabled-elt="find button[type=submit]";
   without that it still submits but never shows busy. hx_attrs is optional, and
   start_toast still pops (toast.js reads it from the submit event's submitter). #}
{% call gth_form("/import", form_attrs={"hx-post": "/import", "hx-target": "#result",
    "hx-disabled-elt": "find button[type=submit]"}) %}
  …
  {{ gth_busy_button("Import", "Importing…", icon="upload", btn_class="btn-primary", submit=True) }}
{% endcall %}

{# combobox.html — behaviour in static/js/combobox.js (combobox_js_url) #}
gth_combobox(name, label, url, value=None, value_label=None, errors=None,
             placeholder="Search…", help_text=None, field_class="mb-3")
gth_combobox_option(value, label)        {# optional {% call %} body for richer row markup #}
gth_combobox_empty(message="No matches")
{# Focusing/typing GETs `url?q=<text>`; the endpoint returns
   gth_combobox_option rows (they carry data-value/data-label). Picking fills
   hidden input `name`; typing clears it, so only a picked value is ever
   submitted. The visible input is `<name>_search` — echo it back as
   value_label on a 422. Keyboard: ↑/↓ move, Enter picks (never submits the
   form), Esc closes the panel (not an enclosing modal), Tab closes. #}

{# segmented.html #}
gth_segmented(name, options, value=None, label=None, field_class="mb-3", help_text=None, errors=None,
              variant=None, id=None)
{# options: [{"value", "label", "style"?, "icon"?}]. Checked = value, or the
   first option. Submits name=<value> like any radio group (arrow keys move
   the selection).
   variant (v0.12): "track" — a muted rounded track sized to its content, the
   checked option a raised thumb in the brand colour, with hover and a brand
   focus ring — or "buttons", the joined full-width Bootstrap group where each
   option's style (a btn-outline-* class, default btn-outline-primary) applies.
   None picks "buttons" when any option sets a style, so per-option colours
   (e.g. Buy/Sell) keep their meaning, and "track" otherwise.
   id (v0.16): the element-id prefix (default "gth-field-<name>"), as on
   gth_select — for two with the same name on one page. #}
```

```python
# toast.py
greentechhub_ui.toast(message, kind="success", *, events=())
# events: extra HX-Trigger events merged into the same header, e.g.
# ["closeModal", "stocksChanged"] — a response can only carry one HX-Trigger.
# A mapping sends each event with a detail value instead of true, e.g.
# {"gth:theme": "light"} to apply a theme a settings form just saved.

# shell.py
greentechhub_ui.shell_globals(*, service_name, nav_items, assets_prefix="/gth-assets",
                              theme_prefix="/gth-static", theme_toggle=True, show_logo=False,
                              navbar_theme=None) -> dict
# Every app.html global in one call (brand, nav_items, all asset URLs pointing at
# the vendored copies). The consumer still mounts static_path/theme_path at those prefixes.
```

### Data tables (v0.7)

A table's navigation is a **config choice**, not a different template. Build a `TableState` from the request's query, fetch with its `offset`/`limit`/`sort`/`direction`/`filters`, hand it the result, and render one `gth_data_table` call — for the full page *and* for every htmx partial:

```python
# table.py
state = greentechhub_ui.TableState.from_query(
    request.query_params,            # any Mapping: FastAPI query_params, Django request.GET
    id="stocks", base_url="/stocks",
    mode="pages",                    # "pages" | "load_more" | "infinite" | "none"
    page_size=25, page_sizes=(25, 50, 100),   # page_sizes: allow-list for ?size= (+ a select)
    sortable=("name", "price"), default_sort="name", default_direction="asc",
    filter_params=("q", "exchange"), # query params that are filters (kept in every URL)
    push_url=False,                  # hx-push-url on sort/filter/page changes
    window=2,                        # pages either side of the current one in the pager
    max_height=None,                 # e.g. "24rem": scroll box + sticky header;
                                     #   infinite mode then observes that box
    user_settings=None,              # v0.12: the viewer's settings; their ui.page_size
)                                    #   becomes the default size (added to page_sizes)
rows, total = repo.list(offset=state.offset, limit=state.limit, sort=state.sort,
                        direction=state.direction, **state.filters)
state = state.with_result(total=total)   # or has_next=... when the count is unknown
template = "_stocks_table.html" if is_htmx_swap(request) else "stocks.html"
```

`user_settings` (v0.12) is the viewer's effective settings, e.g. greentechhub-fastapi's `get_effective_settings`.
Their greentechhub-core `ui.page_size` becomes this table's default size; if `page_sizes` restricts sizes and theirs
isn't one, it's added. A `?size=` in the URL still wins, and the URL omits `size` at the viewer's own default.

Query parameters are fixed: `page`, `size`, `sort`, `dir`, `partial=rows`, plus each `filter_params` name. Anything not allow-listed (an unsortable column, an off-list size, a negative page) is ignored, not trusted. Return the table fragment for htmx swaps — `HX-Request: true` *without* `HX-History-Restore-Request: true` (a history restore needs the whole page) — and the full page otherwise.

```jinja
{# table.html #}
gth_data_table(state, headers, rows, empty_message="Nothing here yet.", table_class="",
               load_more_label="Load more", refresh_event=None)   {# rows via {% call(row) %} #}
{# headers: "Name" or {"label": "Name", "sort_key": "name", "class": "text-end"} —
   a sort_key in state.sortable renders a sort button with aria-sort + caret.
   Renders <div id="{{ state.id }}"> wrapping the table; sort buttons, pager,
   page-size select and gth_table_filter all hx-get into it (outerHTML).
   state.rows_only (a load-more/infinite append, ?partial=rows) renders only
   the rows + the next trailing row. Per mode:
     pages     — "11–20 of 120" summary, optional page-size select, gth_table_pager
     load_more — trailing gth_table_load_more row
     infinite  — trailing row that loads itself on intersect (skeleton + a
                 focus-visible "Load more" fallback button for keyboard users)
     none      — nothing; pass every row
   refresh_event (v0.10): e.g. "stocksChanged" — the table re-requests itself
   (page 1, current sort + filters, no history entry) whenever that event
   fires on <body>, typically from a save's
   HX-Trigger: toast("Saved", events=["stocksChanged"]). #}

gth_table_pager(state, label="Table pages")
{# Bootstrap .pagination in <nav aria-label>: prev, first/last + a window with
   ellipses, next. Real hrefs, so it works without htmx. Prev/next only when
   the total is unknown (with_result(has_next=...)). #}

gth_table_filter(state, placeholder="Search…", search_param="q", label="Search", filter_class="mb-3")
{# A <form role="search"> OUTSIDE the table (so the input keeps focus across
   swaps): typing (300ms debounce) or changing any control in the optional
   {% call %} slot — e.g. gth_segmented, gth_chips — re-requests the table from
   page 1. Slot controls' names must be listed in filter_params. #}

gth_table_load_more(next_url, label="Load more", colspan=99, total=None, infinite=False, root=None, select=None)
{# Low-level trailing row (gth_data_table uses it). infinite=True: fetches on
   intersect, observed within the `root` selector's scroll box if given.
   select: an hx-select when next_url returns a full page, not a rows partial
   — it picks that page's rows (ending with their own trailing row), e.g.
   "#my-tbody > tr". audit_page.html uses it. #}

{# skeleton.html #}
gth_skeleton(lines=3, skeleton_class="")     {# placeholder-glow lines, aria-hidden #}
gth_skeleton_rows(rows=3, colspan=1)         {# placeholder <tr>s #}
```

### Badges, tabs, chips, switch (v0.7)

```jinja
{# badge.html #}
gth_badge(label, tone="neutral", icon=None, pill=True, badge_class="")
{# tone: "good"|"bad"|"warn"|"info"|"neutral"|"brand" (unknown → neutral). Bootstrap's
   *-subtle/*-emphasis pairs, plus a brand pair from theme.css. The label carries
   the meaning — color is reinforcement, not the signal. #}

{# tabs.html #}
gth_tabs(id, tabs, active=None, tabs_class="mb-3")      {# optional {% call(key) %} body #}
{# tabs: [{"key", "label", "icon"?, "url"?}]; active defaults to the first key.
   Bootstrap's data-bs-toggle="tab" does the ARIA + arrow keys (no gth JS).
   With a url the pane is hx-get'd — on page load if active, else on its first
   shown.bs.tab (once) — showing gth_skeleton until then. Without one the pane
   renders caller(key). #}

{# chips.html #}
gth_chips(name, options, values=(), label=None, field_class="mb-3", id=None)
# id (v0.12): element-id prefix, default "gth-field-<name>" — set it when several chip groups
# share a field name (e.g. one per table row) so ids stay unique.
{# options: [{"value", "label", "icon"?}]; btn-check checkboxes as pills, a check
   icon on checked ones. Submits name=<value> per checked chip (FastAPI
   list[str]; Django getlist). #}
gth_switch(name, label, checked=False, value="on", help_text=None, field_class="mb-3",
           input_attrs=None, errors=None, off_value=None, id=None)
{# form-switch with role="switch" in the brand color. Unchecked submits nothing.
   input_attrs: extra attributes, e.g. {"hx-post": "/prefs"} to save on change.
   id (v0.16): the element-id prefix, as on gth_segmented. #}
```

### Multi-select and tags (v0.7)

```jinja
{# multiselect.html — behaviour is combobox.js's multi mode (combobox_js_url) #}
gth_multiselect(name, label, url=None, values=(), allow_create=False, max_items=None,
                max_message=None, errors=None, placeholder="Search…", help_text=None,
                field_class="mb-3")
gth_multiselect_chip(name, value, label)    {# one picked value; combobox.js builds the same markup #}
{# url: a gth_combobox endpoint (gth_combobox_option rows); picked options are
   hidden from its results and the panel stays open for the next pick. Each
   chip carries a hidden `name` input, so the form submits name=<value> per
   pick (FastAPI list[str] = Form([]); Django getlist). values: current picks,
   [{"value", "label"}] — echo them back on a 422. allow_create=True, or no url,
   is a tags input: Enter or comma adds the typed text (an exact label match
   takes the existing option instead); nothing is highlighted until ↑/↓, so
   Enter never silently takes the first suggestion. Backspace on the empty
   input removes the last chip; max_items caps the count, and trying to go over
   it pops a warning toast (max_message, default "You can choose up to N." —
   needs toast_js_url). Typed text that was never picked or made a tag is
   cleared when focus leaves the field. Removing a chip moves focus to the next
   chip without reopening the list; clicking into the input opens it (also
   after Esc). Adds/removals are announced in a polite live region. Chips are
   built with textContent, so a typed tag can't inject HTML. #}
```

### Record picker (v0.7)

```jinja
{# record_picker.html — behaviour in static/js/record-picker.js (record_picker_js_url) #}
gth_record_picker(name, label, url, value=None, value_label=None, errors=None,
                  placeholder="Select…", help_text=None, field_class="mb-3",
                  panel_width="40rem", clearable=True, size="panel", expandable=True,
                  full_page_url=None)                 {# v0.13: see "Record picker: full page" #}
gth_record_picker_row(value, label, row_class="")    {# a pickable <tr>, cells via {% call %} #}
{# For records too rich for a combobox row. Clicking the field (or ↓ on it) opens
   a floating panel and loads `url` into it once. That endpoint returns
   gth_table_filter + gth_data_table (any TableState mode; give the state an id
   unique on the page) with rows wrapped in gth_record_picker_row — the table's
   own sort/filter/pager swaps then work inside the panel unchanged. Those swaps
   target the table, so return only the table when HX-Target is the table's id
   (the first load targets the panel body, which has none):

       with_filter = request.headers.get("HX-Target") != state.id

   Picking fills hidden `name` and `<name>_label` (echo the latter back as
   value_label on a 422), updates the field, fires `change`, closes the panel
   and returns focus to the field. While open the panel lives in <body> — or the
   enclosing .modal, inside Bootstrap's focus trap — positioned under the field
   (above it if there's no room; full-width under 576px). That keeps the panel's
   filter <form> out of your form and stops a modal body clipping it. Keyboard:
   focus starts in the search box; ↓ enters the rows; ↑/↓/Home/End move;
   Enter/Space pick; Esc closes the panel only (not an enclosing modal).
   Not a Bootstrap Popover: its sanitizer strips tables and inputs.
   Two sizes: "panel" (floating under the field) and "modal" (a centred,
   modal-sized popover over a backdrop — fullscreen under 576px — dismissed by
   the backdrop, its ✕ or Esc). The header's Expand/Shrink toggle
   (expandable=True) switches between them without reloading the content;
   `size` is the one each open starts at — size="modal" for big tables. It's
   the same panel restyled, not a second Bootstrap modal, so it works inside
   one. At modal size Tab wraps inside it. An open picker takes Esc first,
   wherever focus is. #}
```

### Record picker: full page (v0.13)

The third size: for a pick that needs the whole list screen (its filters, columns, bulk tools), the panel header can
link to it. The list screen opens **in a new tab**, so nothing typed into the form is lost, and its "Use this record"
buttons send the pick back.

```jinja
{# record_picker.html #}
gth_record_picker(..., full_page_url=None)       {# "Open full page" (↗) in the panel header #}
gth_record_pick_banner(pick_for, label="a form")  {# on the list screen: what's going on, plus a status line #}
gth_record_pick_button(pick_for, value, label, button_class="btn btn-sm btn-primary")  {# "Use this record" #}
```

- `full_page_url` is the list screen's URL. When the panel is about to open, the JS adds `?pick_for=<token>`
  (a random token per picker, other query params kept), so a middle-click carries it too. Opening it closes the panel.
- The list screen reads `pick_for` from the query and passes it to the banner and to one button per row. Both render
  nothing without it, so the same templates serve the normal list. Keep `pick_for` in the `TableState`'s `base_url`
  so the table's own sort, filter and pager swaps keep the buttons:

```python
pick_for = request.query_params.get("pick_for", "")
state = TableState.from_query(request.query_params, id="parts",
                              base_url="/parts?" + urlencode({"pick_for": pick_for} if pick_for else {}), ...)
```

- "Use this record" posts `{value, label}` on a same-origin `BroadcastChannel`. The picker holding the token fills its
  field (the same as picking a row: hidden `name` and `<name>_label`, and a `change` event) and acknowledges, and the
  list tab closes itself. If the browser won't close it, the banner says it was sent. With no reply within a second
  (the form tab was closed), it says the form couldn't be found and the button stays usable.
- Without `BroadcastChannel` the link is hidden. Nothing leaves the origin, and there's no `return=` URL to redirect
  through.

### Action menu (v0.13)

Row actions (edit, archive, delete…) as icon buttons, a "⋯" dropdown, or both. `inline` is the knob, so a table
can keep its icon buttons or fold them away without changing the item list.

```jinja
{# action_menu.html — Bootstrap's dropdown, no JS of its own #}
gth_action_menu(items, label=None, inline=0, menu_class="", button_class="btn btn-sm btn-link text-body", align="end")
```

| Item key | Meaning |
|---|---|
| `label`, `url` | Required (except for a divider). A `javascript:` / `data:` / `vbscript:` url drops the item |
| `method` | None: a link (`<a href=url>`). `get`/`post`/`put`/`patch`/`delete`: a button with `hx-<method>=url` and `hx-swap="none"`, unless `attrs` sets `hx-target`/`hx-swap` |
| `icon` | Bootstrap icon name; inline buttons show only the icon (named "`label` `row label`") |
| `confirm` | `hx-confirm` text (htmx items only) |
| `danger`, `disabled` | Red text; a disabled button, or a link with no href and `aria-disabled` |
| `attrs` | Extra attributes, e.g. `{"hx-target": "#gth-modal-host"}` to load an edit modal |
| `divider` | `{"divider": True}`: a separator inside the menu (dropped when it would lead or trail) |

- `inline`: how many leading actions show as icon buttons before the "⋯" (dividers don't count). `0` (default) puts
  everything in the menu, `None` shows them all as buttons and no menu.
- `label` is the row's name: the toggle is "Actions for `label`" and an icon button "Edit `label`".
- htmx items follow the bulk-action contract: answer with `HX-Trigger` (a toast, plus the table's `refresh_event`)
  rather than HTML. `greentechhub_fastapi.htmx.hx_response(toast(..., events=["recordsChanged"]))` does both.
- The menu uses Popper's fixed strategy, so a `.table-responsive` or scroll-box table never clips it; keyboard
  (Enter/↓/Esc) and click-away come from Bootstrap.

In a `gth_data_table`, use its row actions column instead of a hand-built `<td>` (see
[Row actions](#row-actions)). The macro also works on its own, e.g. in a card header or a plain `gth_table`:

```jinja
<td class="text-end text-nowrap">
  {{ gth_action_menu([
      {"label": "Edit", "icon": "pencil", "method": "get", "url": "/stocks/" ~ s.id ~ "/edit",
       "attrs": {"hx-target": "#gth-modal-host"}},
      {"label": "Archive", "icon": "archive", "method": "post", "url": "/stocks/" ~ s.id ~ "/archive"},
      {"divider": True},
      {"label": "Delete", "icon": "trash", "method": "delete", "url": "/stocks/" ~ s.id,
       "confirm": "Delete " ~ s.code ~ "?", "danger": True},
    ], label=s.code, inline=1) }}
</td>
```

### Description list (v0.13)

Key/value details for a record page, e.g. inside a `gth_card`.

```jinja
{# description_list.html #}
gth_description_list(items, columns=1, label_width="10rem", empty="—", dl_class="")
```

- `items`: a mapping (label → value), `(label, value)` pairs, or mappings `{"label", "value", "help"?, "mono"?}`,
  rendered in order. `help` adds a small line under the value; `mono` sets `font-monospace` (ids, SKUs).
- Values are text and are escaped. Another macro's output, or a `{% set x %}…{% endset %}` capture, is `Markup` and
  passes through (the caller vouches for it, as with `gth_card`'s title), so a status can be a `gth_badge`.
- `None` and `""` show `empty` in secondary text; `0` and `False` are values.
- A `<dl>` on a CSS grid: `columns` label/value pairs per row from 768px (1–4), one pair per row below that, and the
  label stacked above its value under 576px. `label_width` caps the label column.

```jinja
{% set status %}{{ gth_badge(part.status, "info") }}{% endset %}
{% call gth_card(title=part.name) %}
  {{ gth_description_list([
      {"label": "SKU", "value": part.sku, "mono": True},
      {"label": "Status", "value": status},
      {"label": "Price", "value": part.price|money, "help": "Excludes GST."},
      {"label": "Supplier", "value": part.supplier},
    ], columns=2) }}
{% endcall %}
```

### Progress (v0.13)

A progress bar for a task, or a meter for a level, on Bootstrap's `.progress` with the brand accent.

```jinja
{# progress.html #}
gth_progress(value, max=100, label=None, kind="progress", tone=None, show_value=True, value_text=None,
             size=None, striped=False, warn_at=None, bad_at=None, poll_url=None, poll_every="2s",
             id=None, progress_class="")
```

- `kind="progress"` (a sync, an upload) is `role="progressbar"`; `kind="meter"` (a quota, storage) is
  `role="meter"`. Both carry `aria-valuenow`/`min`/`max`, `aria-valuetext` and `aria-label` (`label`, else
  "Progress"). `value` is clamped to 0–`max`.
- The header shows `label` and the value text (`value_text`, else "42%"); `show_value=False` hides it and keeps the
  aria. `value=None` on a progress bar is indeterminate: a full animated striped bar, no `aria-valuenow`, "Working…".
- `tone`: `good|bad|warn|info|neutral|brand` (default brand). A meter given `warn_at`/`bad_at` (fractions of `max`)
  and no `tone` turns warn/bad by itself. The value text always says the number, so colour is never the only cue.
- `size="sm"` is a slim bar; `striped` adds stripes (animated while polling). Under `ui.motion="reduce"` (or the OS's
  reduced motion) the stripes stand still.

**Live progress.** Give the bar an `id` and a `poll_url`: it re-fetches itself every `poll_every` (`hx-get`,
`outerHTML`). The endpoint returns a fresh bar, still with `poll_url` while running and without it once done
(or answers 286), so polling stops:

```python
@app.get("/sync/progress")
async def sync_progress(request: Request):
    done, total = await sync_status()
    return templates.TemplateResponse(request, "_sync_progress.html", {
        "done": done, "total": total,                     # gth_progress(done, max=total, id="sync",
        "poll_url": "/sync/progress" if done < total else None,  #   poll_url=poll_url, value_text=...)
    }, headers={} if done < total else {"HX-Trigger": toast("Sync complete")})
```

### Alert banner (v0.13)

Site-wide strips for maintenance or degraded service, above the navbar on every page.

```jinja
{# alert_banner.html — dismissal in static/js/alert-banner.js (alert_banner_js_url) #}
gth_alert_banner(message, tone="info", id=None, dismissible=True, icon=None, action=None, html=False)
```

- `tone`: `info|warn|bad|good|neutral`, each with a default icon (or `icon=`). `bad`/`warn` announce as
  `role="alert"`, the rest as `role="status"`.
- `message` is text and escaped; `html=True` is for trusted, server-built markup only (as with `toast`).
  `action={"label", "url"}` adds a link; only http(s) and relative URLs are kept.
- **The slot.** `app.html` renders the optional `site_banners` context key (a list of these kwargs) inside its
  `{% block banner %}`, so a page can still override the block. Nothing renders without it.
- **Dismissing** needs `alert_banner_js_url` (`shell_globals()` sets it); without it there's no close button.
  A banner with an `id` remembers the dismissal in `localStorage` against a hash of its message: it stays hidden on
  every page, from before first paint (a small script in `app.html`'s head), and shows again once the message
  changes. Without an `id` it only closes for that page view.

Feeding it from greentechhub-core's settings, e.g. an APP setting `site.banner` an admin edits on `/settings`:

```python
from greentechhub_fastapi.settings import settings_context

def banners_context(request):                    # another Jinja2Templates context processor
    text = settings_context(request).get("user_settings", {}).get("site.banner")
    return {"site_banners": [{"message": text, "tone": "warn", "id": "site"}]} if text else {}
```

Editing the text brings the banner back for everyone who dismissed the old one.

## Shipped signatures (v0.8)

### Navigation model

```python
# navigation.py — NavItem gains optional keys; flat v0.4 lists are unchanged
{"label": "Data", "icon": "table", "url": "/data",        # url optional on a group
 "children": [...],                                          # a group
 "badge": {"label": "3", "tone": "warn"},                    # static count (gth_badge tones)
 "badge_url": "/nav-badges/health", "badge_event": "healthChanged",  # live count
 "match": "exact"}                                           # default "prefix"

greentechhub_ui.navigation.nav_trail(items, current_path) -> list        # ancestors → best match
greentechhub_ui.navigation.mark_active(items, current_path) -> list      # copies with active/expanded
greentechhub_ui.navigation.breadcrumbs_for(items, current_path) -> list  # gth_page_header format
greentechhub_ui.navigation.flatten(items) -> list                        # {label, path, url, icon}
# Matching: an exact path beats the longest prefix; "/" and match="exact" only match exactly; an
# in-page anchor child (/forms#x) never beats its page. filter_by_scope recurses and drops emptied groups.

greentechhub_ui.shell_globals(..., layout="navbar")
# layout="sidebar" moves nav_items into gth_sidebar. Also installs the globals
# nav_breadcrumbs(path), nav_mark_active, nav_flatten, and sidebar/tree/command-palette JS URLs.
```

### Sidebar layout

```jinja
{# sidebar.html — app.html renders it for layout="sidebar"; usable standalone #}
gth_sidebar(nav_items, current_path=None, show_filter=True, label="Main", id="gth-sidebar-nav")
gth_sidebar_rail_toggle()
{# A <nav> of lists with disclosure buttons — the APG navigation pattern, NOT
   role="tree". Groups open along the active trail (nav_mark_active); a group's
   own url becomes an "Overview" first child. The filter hides non-matches and
   opens the groups holding matches; clearing restores. From 992px the rail
   toggle collapses it to icons (tooltips; badges as dots; groups open as
   flyouts, closed by Esc / a click elsewhere), remembered in localStorage and
   applied before first paint. Until this browser toggles it, the starting
   state is the viewer's ui.sidebar_default from user_settings (v0.12;
   "rail" or "expanded"). Below 992px it's Bootstrap's offcanvas-lg drawer
   (a link click closes it). sidebar.js also remembers which groups were
   opened by hand, and keeps the list's scroll position across page loads
   (per tab), always bringing the current page's link into view — without
   moving focus, which stays with the page. {% block sidebar_extra %} fills the footer. #}

{# navbar.html #}
gth_navbar(..., sidebar=False, show_search=False)
{# sidebar=True: drawer button, brand, search, theme toggle — no items. In the
   default mode an item with children renders as a dropdown. #}

{# badge.html #}
gth_nav_badge(item, badge_class="")
{# A NavItem's badge (static) or badge_url (hx-get on load and on badge_event
   from <body>; the endpoint returns a gth_badge, or nothing to hide it). #}
```

### Command palette

```jinja
{# command_palette.html — app.html includes it when command_palette_js_url is set
   (always in layout="sidebar"; show_command_palette in the default layout) #}
gth_command_palette(nav_items, search_url=None, placeholder="Jump to…", id="gth-command")
gth_command_item(label, url, icon=None, hint=None)   {# a search_url result row #}
{# A native <dialog> (showModal: top layer, backdrop, inert page, Esc). Nav
   entries (nav_flatten) are embedded as JSON and filtered client-side, ranked
   label-starts-with > label-contains > path-contains; search_url (?q=, 200ms
   debounce, 2+ chars) adds server results. Ctrl/⌘+K or [data-gth-command-open]
   opens it; ↑/↓, Enter goes, Esc/backdrop close and return focus. #}
```

### Tree

```jinja
{# tree.html — behaviour in static/js/tree.js (tree_js_url) #}
gth_tree(id, nodes, label, select=None, name=None, lazy_url=None, detail_target=None, tree_class="")
gth_tree_nodes(nodes, level, tree_id, select=None, lazy_url=None)   {# a lazy_url response #}
{# nodes: [{"id", "label", "icon"?, "children"?, "has_children"? (lazy),
   "expanded"?, "selected"?/"checked"?, "badge"?, "url"? (detail)}]
   select="single": aria-selected, hidden `name` = the selected id.
   select="multi": tri-state aria-checked; a node checks its whole subtree,
   ancestors recompute to true/mixed/false, lazy children inherit a checked
   parent; `name` gets the TOP-MOST checked ids, each standing for its subtree
   (so unloaded children are covered).
   lazy_url: GET <lazy_url>?parent=<id>&level=<n> on a node's first expand —
   return gth_tree_nodes(children, level, tree_id, select, lazy_url).
   detail_target: activating a node with a url loads it there.
   Keyboard (APG): ↑/↓, → expand/first child, ← collapse/parent, Home/End,
   Enter activate, Space select/check, letters jump. #}
```

### Toasts (v0.8)

```python
# toast.py
greentechhub_ui.toast(message, kind="success", *, title=None, icon=None, action=None,
                      duration=5000, variant="surface", html=False, events=()) -> str
# kind: success | info | warning | danger | neutral (aliases warn, error; unknown → neutral).
# action: {"label", "url"} (http(s)/relative only — javascript: etc. are dropped).
# duration: ms; 0 = stays until closed. variant: "surface" (default — theme background,
# kind-coloured accent + icon; readable in both colour modes) or "solid" (coloured fill,
# contrast-matched close). Options at their defaults are omitted from the payload, so
# toast("Saved") is still just {"showToast": {"message", "kind"}}.
# The message is TEXT. html=True renders it as HTML — only for markup the server itself
# produced and escaped (a template render), NEVER for anything holding user input.
# events: names (each sent as true) or a {name: detail} mapping, e.g. {"gth:theme": "light"}.
```

```jinja
{# toast.html — the same markup, server-side, for a `flashes` list #}
gth_toast_flashes(flashes)
{# Each flash: {message, kind, title?, icon?, action?, variant?, html?} — dict or object
   (greentechhub_core FlashMessage renders identically). Rendered visible, no auto-hide. #}
```

Warning/danger toasts are `role="alert"` (assertive); the rest `role="status"` (polite). An auto-hiding
toast shows a countdown bar that pauses while hovered or focused, in step with Bootstrap's own timer.
Before v0.8 the message was injected as HTML (`innerHTML`) — a toast built from user input could inject
markup; it's text now.

### Inline alerts (v0.14)

```jinja
{# toast.html — the toast card as page content #}
gth_alert(message, kind="info", title=None, icon=None, action=None, variant="surface", html=False, alert_class="mb-3")
{# Same vocabulary as toast() and flashes: kind (aliases warn, error), title, icon,
   action {label, url} (javascript: etc. dropped), variant, html (trusted markup only). #}
```

The same card as a toast, used where the message belongs to a place on the page rather than to a moment:

| | Toast / static flash | `gth_alert` | `gth_alert_banner` |
|---|---|---|---|
| For | Something that just happened | A form or result error, a "not set up yet" notice | Site-wide notice (maintenance) |
| Lifetime | Auto-hides or closes | Stays until the page or panel changes; no close button | Dismissal remembered per message |
| Layout | Floating 24rem card in `#gth-toast-container` | Its container's width, in the flow, no shadow | Full-width strip above the navbar |

Warning/danger alerts are `role="alert"`, so one swapped in (an htmx result panel) is announced; the rest are
`role="status"`. There's no `aria-live`, since it's page content rather than a notification.

```jinja
{% if error %}
  {{ gth_alert(error, kind="danger", title="Couldn't import " ~ filename,
      action={"label": "Open Settings", "url": "/settings#email"}) }}
{% endif %}
```

### Result panel (v0.16)

```jinja
{# result_panel.html #}
gth_result_panel(heading, badges=(), problems=None, error=None, link=None, error_title=None,
                 error_action=None, problems_heading="Problems")
{# badges: (label, tone) pairs or {label, tone} dicts (gth_badge's tones). problems: messages.
   A {% call %} body renders after the problems. link: (url, label) or {url, label}.
   error: a danger gth_alert (title error_title or heading, action error_action) instead. #}
gth_live_region(id, politeness="polite", region_class="")
{# the empty aria-live target an htmx form swaps the result into #}
```

An operation's result, such as an import or a sync: either an error alert, or a card of count badges, a problems
list and a follow-up link. Each part is left out when it's empty.

```jinja
<form hx-post="/import" hx-target="#import-result" hx-encoding="multipart/form-data">…</form>
{{ gth_live_region("import-result") }}

{# _import_result.html, the response #}
{% call gth_result_panel("Results — " ~ filename,
    badges=[(s.total ~ " rows", "neutral"), (s.created ~ " imported", "good" if s.created else "neutral")],
    error=error, error_title="Couldn't import " ~ filename,
    link=("/transactions", "View transactions") if s.created else None) %}
  {% if s.row_errors %}{# a gth_table of row errors and a note #}{% endif %}
{% endcall %}
```

### Back to top (v0.8)

```jinja
{# back_to_top.html — app.html renders it when back_to_top_js_url is set (shell_globals sets it) #}
gth_back_to_top(threshold=400, label="Back to top")
{# Appears past `threshold` px of scroll; scrolls to the top (instantly under
   prefers-reduced-motion) and moves focus to <main>. The toast stack lifts above it. #}
```

### Loading bar (v0.17)

```jinja
{# loading_bar.html — app.html renders it when loading_bar_js_url is set (shell_globals sets it) #}
gth_loading_bar(delay=300)
{# A 3px bar fixed to the top of the viewport, shown once an htmx request has run for
   `delay` ms (app.html passes the loading_bar_delay global), creeping towards the end
   while any request is in flight and completing when the last one ends. Each request
   counts until its xhr's loadend (success, error, abort or timeout). aria-hidden; a
   static full-width bar under reduced motion. #}
```

### Record picker panel layout (v0.8)

The panel is layered at both sizes: its header, the endpoint's `gth_table_filter` and the data table's
footer (summary, page size, pager) stay put, and only the table scrolls. That relies on the endpoint
returning `gth_table_filter` + `gth_data_table` as the panel body's direct children (anything else still
scrolls as a whole). Near the end of a page the picker scrolls the page — adding room inside `<main>` if
needed, removed on close — so the whole panel fits below its field.

## Shipped signatures (v0.9) — wiring helpers

Framework-neutral (jinja2 + stdlib only); see [docs/contract.md](contract.md#setup-fastapi-and-django) for the
FastAPI and Django halves side by side.

```python
greentechhub_ui.template_dirs() -> list[Path]                     # app.html + component dirs
greentechhub_ui.static_dirs(assets_prefix="/gth-assets", theme_prefix="/gth-static") -> dict[str, Path]
greentechhub_ui.install(env, **shell_globals_kwargs) -> env        # loaders after the app's; idempotent
greentechhub_ui.render_macro(env, template, macro, *args, **kwargs) -> str   # env globals in scope
greentechhub_ui.htmx.is_htmx(headers) / wants_fragment(headers) / hx_target(headers)
greentechhub_ui.htmx.trigger(*events, **detail_events) -> str    # HX-Trigger for bare events
TableState.is_own_swap(headers) -> bool                           # HX-Target is this table
```

```jinja
{# templates/page.html — optional page base #}
{% extends "page.html" %}   {# context: page_title, page_subtitle?, current_path #}
{% block header_actions %}<button class="btn btn-sm btn-primary">New</button>{% endblock %}
{% block page %}…{% endblock %}
```

## Shipped signatures (v0.10)

### Automatic error toasts

`toast.js` (already loaded through `toast_js_url`) toasts any htmx request that fails, so a 4xx/5xx
(which htmx doesn't swap), a dropped connection or a timeout is never silent:

| Failure | Title | Message |
|---|---|---|
| 401 / 403 / 409 | Signed out / Not allowed / Conflict (warning) | a JSON `detail`, else a default |
| 404 | Not found | a JSON `detail` (e.g. FastAPI's `HTTPException`), else "It may have been deleted." |
| other 4xx / 5xx | Request failed / Server error | a JSON `detail`, else "…(status)." |
| `htmx:sendError` | Can't reach the server — or You're offline when `navigator.onLine` is false | |
| `htmx:timeout` | Request timed out | |

- **A server toast wins.** A response whose `HX-Trigger` already carries `showToast` (e.g.
  `hx_response(toast("Reports unavailable", "danger"), status_code=503)`) shows only that one.
- **422 is left alone** — it's `gth_form`'s inline validation errors, which `app.html` swaps in.
- **Opt out** with `data-gth-error-toast="off"` on the element or any ancestor (on `<body>`: app-wide), e.g.
  for a background poll whose failure the page already shows another way.
- The `detail` is shown as text, and only when it's a short string. The same title and message within 4s
  shows once, so a failing poll or a burst of lazy loads doesn't stack toasts.
- A 401 carrying `HX-Redirect` (gth-fastapi's `require_page_identity`) never toasts: htmx navigates to the
  login page first.

## Shipped signatures (v0.11)

### Date range

```jinja
{# date_range.html — behaviour in static/js/date-range.js (date_range_js_url) #}
gth_date_range(name_from="date_from", name_to="date_to", value_from=None, value_to=None,
               label="Date range", hide_label=False, presets=("today", "month", "fy", "last_fy"),
               fy_start_month=7, errors=None, help_text=None, field_class="mb-3")
{# Two native <input type="date">s submitting YYYY-MM-DD (empty = open end).
   presets picks and orders the chips; unknown keys are skipped, () renders
   none. fy_start_month (1-12) sets the financial year: 7 = 1 Jul – 30 Jun.
   The chips render hidden and date-range.js shows them, so without JS the
   inputs still work. A chip fills both inputs from the browser's local date
   and fires one bubbling `change`; the chip matching the current inputs is
   aria-pressed. errors/help_text describe both inputs. #}
```

Inside a `gth_table_filter` slot it re-queries the table from page 1 on a chip click or a date edit; add both
names to `filter_params` and parse them yourself (`TableState` keeps filters as strings):

```jinja
{% call gth_table_filter(table) %}
  {{ gth_date_range(value_from=table.filters.get("date_from"), value_to=table.filters.get("date_to"),
      hide_label=True, field_class="mb-0") }}
{% endcall %}
```

### File drop

```jinja
{# file_drop.html — behaviour in static/js/file-drop.js (file_drop_js_url) #}
gth_file_drop(name, label, accept=None, max_size=None, multiple=False, errors=None,
              help_text=None, prompt=None, field_class="mb-3", input_attrs=None)
{# A dashed drop zone labelling a real <input type="file"> (visually hidden, still
   focusable — its focus ring is drawn on the zone). accept: ".csv,.xlsx" or a
   sequence; max_size: bytes. Both become the hint ("CSV, XLSX · up to 5 MB") and
   the client-side check on every pick or drop: a rejected file is removed from
   the input and gets its own line in the error list ("big.csv — larger than
   5 MB"). Without multiple, extra dropped files are rejected the same way.
   errors: server messages, shown in the same list until the next pick. #}
```

The enclosing form sends the upload, so give it `hx-encoding="multipart/form-data"` (or `enctype`). While
that request runs, the progress bar follows `htmx:xhr:progress`. htmx fires that event for the response download
as well, so once the upload reaches 100% the bar switches to an indeterminate "Processing…" and
stays there until `htmx:afterRequest`.

**The server still has to check type and size**, because the client check is only a convenience. When
nothing was chosen, the browser still sends an empty file part. Starlette parses that as a `str`, so
`list[UploadFile] = File()` answers with FastAPI's JSON 422. Instead, take `UploadFile | None = File(None)`
or read `await request.form()` and keep only the parts with a filename, as the playground's `/demo/upload`
does. Then return the form re-rendered with `errors` and a 422, which `app.html` swaps in:

```jinja
{% call gth_form("/import", form_attrs={"hx-post": "/import", "hx-encoding": "multipart/form-data",
    "hx-target": "this", "hx-swap": "outerHTML"}) %}
  {{ gth_file_drop("file", "File", accept=(".csv", ".xlsx"), max_size=5 * 1024 * 1024, errors=errors) }}
  <button type="submit" class="btn btn-primary">Import</button>
{% endcall %}
```

### Bulk selection

```jinja
{# table.html — behaviour in static/js/table-select.js (table_select_js_url) #}
gth_data_table(state, headers, rows, ..., bulk_actions=None, select_name="ids")
gth_table_select_cell(value, label)    {# first <td> of each row: a checkbox for `value`, "Select <label>" #}
{# bulk_actions: [{"label", "url", "icon"?, "style"? (default "btn-outline-secondary"),
                   "confirm"? (hx-confirm), "attrs"? (extra attributes)}]
   A non-empty list adds a checkbox column (a tri-state select-all in the header,
   headers and colspans shift by one) and a bar under the table that sticks to the
   viewport bottom while anything is selected: "3 selected (1 on other pages)",
   one button per action, and "Clear selection". Each button hx-posts every
   selected value as `select_name` (repeated) with hx-swap="none". #}
```

The selection is a set of row values that table-select.js keeps per table id. It lasts through sorting, the
pager, the page size, load-more and infinite appends, and `refresh_event` re-queries. It's cleared when the
filters change, so an action never reaches rows the current filter hides. It's also cleared after an action
succeeds, by "Clear selection", and by Esc. It isn't kept across a full page reload. Shift+click selects a
range of the rows shown.

Answer the action with an `HX-Trigger`, since nothing is swapped. Usually that's a toast carrying the table's
`refresh_event`, so the table re-queries with its sort and filters:

```python
@app.post("/stocks/archive")
async def archive(request: Request):
    ids = (await request.form()).getlist("ids")
    n = await repo.archive(ids)
    return hx_response(toast(f"Archived {n} stocks.", events=["stocksChanged"]))
```

```jinja
{% call(s) gth_data_table(table, headers, stocks, refresh_event="stocksChanged",
    bulk_actions=[{"label": "Archive", "url": "/stocks/archive", "icon": "archive"},
                  {"label": "Delete", "url": "/stocks/delete", "style": "btn-outline-danger",
                   "confirm": "Delete the selected stocks?"}]) %}
<tr>{{ gth_table_select_cell(s.id, s.symbol) }}<td>{{ s.symbol }}</td>…</tr>
{% endcall %}
```

### Row actions

```jinja
{# table.html — gth_action_menu in a column of its own #}
gth_data_table(state, headers, rows, ..., row_actions=False, row_actions_label="Actions")
gth_table_actions_cell(items, label=None, inline=None, button_class="btn btn-sm btn-link text-body", align="end")
{# row_actions=True adds a trailing column for per-row actions; end each row with
   gth_table_actions_cell. Its header is visually hidden (row_actions_label, for
   screen readers) and the empty-state and load-more rows span it. #}
```

`items`, `label` and `inline` are [`gth_action_menu`](#action-menu-v013)'s. Here `inline` defaults to `None`, so every
action is an icon button; pass `0` to fold them into the "⋯" menu or `N` to keep the first `N` as buttons. Don't
add a `""` header for the column yourself: with [view options](#column-visibility-and-density) a blank header
would be listed in the View menu as an unlabelled toggle. The row-actions column is never listed and never hidden.

```jinja
{% call(s) gth_data_table(table, headers, stocks, refresh_event="stocksChanged", view_options=True, row_actions=True) %}
<tr>
  <td>{{ s.symbol }}</td>…
  {{ gth_table_actions_cell([
      {"label": "Edit", "icon": "pencil", "method": "get", "url": "/stocks/" ~ s.id ~ "/edit",
       "attrs": {"hx-target": "#gth-modal-host"}},
      {"label": "Delete", "icon": "trash", "method": "get", "url": "/stocks/" ~ s.id ~ "/delete",
       "attrs": {"hx-target": "#gth-modal-host"}, "danger": True},
    ], label=s.symbol) }}
</tr>
{% endcall %}
```

### Column visibility and density

```jinja
{# table.html — behaviour in static/js/table-view.js (table_view_js_url) #}
gth_data_table(state, headers, rows, ..., view_options=False)
{# view_options=True adds a "View" menu above the table: a checkbox per column,
   Comfortable/Compact density (Bootstrap's table-sm), and "Reset view".
   Header dicts gain:
     "key"       the column's stored name (default: sort_key, then label)
     "hideable"  False pins the column: always shown, its checkbox disabled
     "hidden"    True hides it until the user shows it #}
```

The choice is stored in `localStorage["gth-table-view:<pathname>#<table id>"]`, so it's per browser, per page and
per table. With nothing stored, density starts from the viewer's `ui.density` (`<html data-gth-density>`, v0.12), and
Comfortable on a compact page keeps comfortable cells. It's re-applied to every swap of the table (sort, pager, filters, `refresh_event`) and to every
load-more or infinite append, so hidden columns stay hidden. A column is hidden by index: its `<th>` and the same
cell of every body row. Rows with a `colspan` cell, such as the empty state or the load-more row, are left alone,
so **keep one `<td>` per header in your rows**. The bulk-selection checkbox column and the [row actions](#row-actions) column are never listed or hidden. At least one
column always stays shown. Without JS the menu stays hidden and every column shows.

### Export

```python
TableState.from_query(..., export_base_url=None)   # the consumer's CSV endpoint, e.g. "/stocks/export.csv"
TableState.export_url -> str | None                # that endpoint + the current filters and sort; never page/size
```

```jinja
gth_data_table(state, headers, rows, ..., export_label="Export CSV")
{# With state.export_url set, an `export_label` download link sits in the toolbar above
   the table (next to the View menu). It's inside the table's wrapper, so every sort,
   filter and refresh_event swap re-renders it with the current URL. It's a plain
   <a download>, so it works without JS. #}
```

gth-ui builds the URL, and the consumer writes the CSV. Build the export's state with **the same
`from_query` arguments** as the table, so it takes the same allow-listed filters and sort. Then fetch every
matching row and ignore `offset`/`limit`:

```python
def _stocks_state(query, **kw):
    return TableState.from_query(query, id="stocks", base_url="/stocks", sortable=("symbol", "price"),
                                 filter_params=("q", "market"), export_base_url="/stocks/export.csv", **kw)

@app.get("/stocks/export.csv")
async def export_stocks(request: Request):
    state = _stocks_state(request.query_params, mode="none")
    rows = await repo.list(sort=state.sort, direction=state.direction, **state.filters)
    return csv_download([["Symbol", "Name", "Price"],
                         *([r.symbol, r.name, csv_value(r.price)] for r in rows)], "stocks.csv")
```

`csv_download` and `csv_value` are greentechhub-fastapi's (v0.15, `greentechhub_fastapi.downloads`): a UTF-8
attachment with a BOM so Excel reads it as UTF-8, and Decimals and dates written plainly. For very large tables,
stream the rows with `StreamingResponse` instead of building one string.

#### A pane without a TableState (v0.16)

```jinja
{# table.html #}
gth_filter_bar(url, target, export_url=None, export_label="CSV", trigger="change", bar_class="mb-3")
{# A <form> whose {% call %} controls re-request `url` into the htmx `target` on `trigger`,
   with a gth_download_button at the end of the row when export_url is set. #}
gth_download_button(url, label="CSV", button_class="btn-outline-secondary gth-download")
{# A plain <a download> styled as a button; gth_data_table's export link is one. #}
```

For a report or summary under a plain `gth_table`, where there's no `TableState` to carry the filters:

```jinja
{% call gth_filter_bar("/reports/gains", "closest .tab-pane",
                       export_url="/reports/gains.csv?fy=" ~ report.fy) %}
  {{ gth_select("fy", "Financial year", fy_options, value=report.fy, id="gains-fy", field_class="mb-0") }}
{% endcall %}
```

### Form field extras

```jinja
{# form.html — the counter's behaviour in static/js/char-counter.js (char_counter_js_url) #}
gth_form_field(name, label, value=None, type="text", ..., help_text=None, errors=None, input_attrs=None,
               prefix=None, suffix=None, maxlength=None, counter=None, rows=3, id=None, copy=False)
{# prefix / suffix: Bootstrap input-group add-ons — "$", "%", "AUD", "kg". They're in the
   field's aria-describedby, so they're read with it; errors stay below the group.
   maxlength: the native limit. With it, counter defaults on: an "N / max" line under the
   field (right without JS — the server renders the starting count), amber from 90% and
   red at the limit. counter=False keeps the limit without the line.
   type="textarea": a <textarea rows=rows> with the same label, ids, help, errors and
   counter; step/min/max don't apply.
   id (v0.15): the element-id prefix (default "gth-field-<name>") for the input, its label
   and its help/error/prefix/suffix/counter ids.
   copy (v0.20): a gth_copy_button for the field's value at the end of its input-group. #}

{# field_group.html (v0.20) — a {% call %} block #}
gth_field_group(title=None, description=None, id=None, group_class="")
{# A <fieldset class="gth-field-group"> with `title` as its <legend>, so screen readers
   announce the group with each field. description: a hint under the legend, the
   fieldset's aria-describedby when an `id` is given. Consecutive groups get a divider. #}

{# copy_button.html (v0.20) — the behaviour in static/js/copy.js (copy_js_url) #}
gth_copy_button(target=None, text=None, label="Copy", copied_label="Copied", icon="clipboard",
                icon_only=False, button_class="btn-outline-secondary", size="sm")
{# Copies the `target` element's text (a CSS selector: a field's value, otherwise its
   textContent) or a literal `text`. On success the label shows `copied_label` with a
   tick for 2 s, announced politely. Without the clipboard (an insecure origin, a denied
   permission) it selects the target field's text and a warning toast says to press
   Ctrl+C. Renders nothing without copy_js_url. icon_only hides the label visually (it
   stays the accessible name); size=None inside an input-group. #}
```

```jinja
{{ gth_form_field("budget", "Budget", value=budget, type="number", step="0.01", prefix="$", suffix="AUD") }}
{{ gth_form_field("notes", "Notes", value=notes, type="textarea", maxlength=140, help_text="Optional.") }}
{{ gth_form_field("webhook", "Webhook URL", value=webhook_url, input_attrs={"readonly": "readonly"}, copy=True) }}
{{ gth_copy_button(text=invite_link, label="Copy invite link") }}
{% call gth_field_group("Delivery", description="Where the report is sent.", id="report-delivery") %}
  {{ gth_form_field("email", "Email", type="email", value=email) }}
{% endcall %}
```

A call without the new arguments renders exactly as before. `maxlength` only stops the browser, so the server must
still check the length and answer with `errors`. The counter measures what the browser measures, UTF-16 units,
so an emoji counts as 2, the same as `maxlength` does.

### Formatting filters

`install()` registers eight filters from `greentechhub_ui.formatting`. **It never replaces a filter of the same name
that the app already registered**, so an app's own `money` wins.

```jinja
{{ value|money(symbol="$", places=2) }}   {# 1234.5 → $1,234.50 · -1234.5 → -$1,234.50 · |money("") → 1,234.50 #}
{{ value|number(places=None) }}           {# Decimal("100.500") → 100.5 · 100 → 100 (never 1E+2) · 1234567.891 → 1,234,567.891 #}
{{ value|date(fmt=None) }}                {# date / datetime / ISO string → 5 Feb 2025 · |date("%Y-%m-%d") → 2025-02-05 #}
{{ value|datetime(fmt=None) }}            {# → 5 Feb 2025 13:45 (v0.12); a plain date has no time #}
{{ value|tone(places=None) }}             {# 12.5 → text-success · -3 → text-danger · 0 → "" (v0.16) #}
{{ fy|fy(start_month=7) }}                {# 2024 → 2024–25 · 1999 → 1999–00 · start_month=1 → 2024 (v0.16) #}
{{ n|pluralise("transaction") }}          {# 1 → 1 transaction · 3 → 3 transactions · 1234 → 1,234 transactions #}
{{ n|pluralise("entry", "entries") }}     {# an irregular plural · show_count=False → the noun alone #}
{{ at|relative_time }}                    {# just now · 5 minutes ago · yesterday · in 3 days · a week+ → the date (v0.20) #}
```

```jinja
{# amount.html (v0.16) — needs the money / number / tone filters #}
gth_amount(value, kind="money", places=None, amount_class="")
{# <span class="gth-amount text-success">$1,234.50</span>: coloured by sign, plain at zero.
   kind "number" uses the number filter. The tone is judged at the shown precision,
   so -0.004 as "$0.00" isn't red. #}
```

- **Empty in, empty out:** `None` and `""` render nothing, and a value that can't be parsed renders as-is. A
  filter never raises and breaks the page.
- **Floats are safe:** values go through `str()` before `Decimal`, so `0.1|number` is `0.1`, not the float's
  binary expansion. There's no need for PyFinBot's old `|string|qty` dance.
- **`money`:** rounds half-up (`2.675` → `$2.68`), puts the sign before the symbol, and never shows `-$0.00`.
  `number(places=n)` gives fixed decimals the same way.
- **`tone` and `fy` (v0.16):** `tone` is the colour class for a gain or loss (`gth_amount` wraps it). `fy` is
  greentechhub-core's `dates.fiscal_year_label`, copied because this package doesn't import core at runtime; a test
  keeps the two in step.
- **`pluralise`:** exactly ±1 is singular, everything else (0 too) plural, and the plural defaults to the noun plus
  "s". It's also `greentechhub_ui.pluralise(n, "transaction")` for a toast built in route code.
  `show_count=False` gives the noun alone, for when the number is shown elsewhere.
- **`date`:** the default `5 Feb 2025` reads the same to AU and US readers. Use `fmt` for anything else. It
  avoids `%-d`, which Windows doesn't support.
- **The viewer's preferences (v0.12):** with `user_settings` in the template context (greentechhub-fastapi's
  `settings_context` supplies it), `date` and `datetime` follow greentechhub-core's:
  - `locale.date_format`: `iso` (2025-02-05), `dmy` (05/02/2025), `mdy` (02/05/2025), `long` (5 Feb 2025);
  - `locale.timezone`: an *aware* datetime is converted first, so 23:30 UTC shows as the next morning in Sydney.
    Naive datetimes and plain dates are left alone, and an unknown zone is ignored;
  - `locale.time_format`: `24h` (13:45) or `12h` (1:45 pm).

  `money` and `number` follow `locale.number_format`: `comma_dot` (1,234.56), `dot_comma` (1.234,56) or
  `space_comma` (1 234,56, with a non-breaking space so a number never wraps). Only the digits change; the sign and
  symbol stay put (`-$1.234,50`).

  Without `user_settings` they render as before. An explicit `fmt`, or keyword (`|date(date_format="iso")`,
  `|datetime(time_format="12h", tz="UTC")`, `|money(number_format="comma_dot")`), wins.

They're plain functions too, e.g. for a CSV export:

```python
from greentechhub_ui.formatting import format_date, format_datetime, money, number

format_date(value, fmt=None, *, date_format=None, tz=None)
format_datetime(value, fmt=None, *, date_format=None, time_format=None, tz=None)
money(value, symbol="$", places=2, *, number_format=None)
number(value, places=None, *, number_format=None)
tone(value, places=None)
fiscal_year_label(fy, start_month=7)
```

The plain functions never read `user_settings`, so a CSV export keeps `1,234.56` unless you pass `number_format`.

## Shipped signatures (v0.12)

### Select

```jinja
{# select.html #}
gth_select(name, label, options, value=None, errors=None, help_text=None, placeholder=None,
           field_class="mb-3", input_attrs=None, hide_label=False, id=None)
{# options: {"value", "label"} dicts, (value, label) pairs (core Setting.choices' shape), or bare
   values. value is compared as a string, so 25 selects "25". placeholder adds an empty first
   option. Same ids, aria-describedby and error layout as gth_form_field.
   hide_label (v0.14): the label stays for assistive tech only.
   id (v0.15): the element-id prefix, default "gth-field-<name>" — as gth_chips(id=). #}
```

In a `gth_table_filter` bar, hide the label and drop the margin, as with `gth_date_range`. The name goes in the
`TableState`'s `filter_params`, and the placeholder option ("All types", submitting `""`) clears the filter:

```jinja
{% call gth_table_filter(table) %}
  {{ gth_select("type", "Type", types, value=table.filters.get("type"), placeholder="All types",
      hide_label=True, field_class="mb-0") }}
{% endcall %}
```

`gth_segmented` gains `help_text=None, errors=None` and `gth_switch` gains `errors=None, off_value=None`.
Without them both render exactly as before. With `off_value`, the switch adds a hidden input carrying it ahead of the
checkbox, so an unchecked switch still submits a value. Starlette's and Django's form `get()` both return the last
value, so a checked switch reads as its own `value`.

### Settings

Rendering for [greentechhub-core's settings](https://github.com/GreenMachine582/greentechhub-core/blob/dev/docs/settings.md).
The macros duck-type: a setting is anything with `key`, `type`, `label`, `default` and optionally `help_text`,
`choices`, `min`, `max`, `group`, `secret`, and for a `str` field `input_type` and `readonly`. Core's `Setting` works as-is, and so does a plain dict. gth-ui doesn't import
core. Field names are the setting keys (`ui.theme`), which is what core's `registry.coerce(key, raw)` takes back.

```jinja
{# settings.html #}
gth_setting_field(setting, value=None, errors=None, name=None, field_class="mb-3", segmented_max=4)
gth_settings_section(id, title, settings, values=None, errors=None, action=None, description=None,
                     error=None, submit_label="Save", form_attrs=None, layout="rows")
gth_setting_row(label, help_text=None, for_id=None, row_class="mb-3")   {# a {% call %} block #}
```

| `setting.type` | Widget |
|---|---|
| `bool` | `gth_switch`, submitting `"true"`, or `"false"` when unchecked (`off_value`) |
| `choice` with `segmented_max` (4) or fewer options | `gth_segmented` |
| `choice` with more | `gth_select` |
| `int` | `gth_form_field(type="number", step=1)` with `min`/`max` |
| `str` | `gth_form_field`; `input_type` sets the `<input type>` (`"email"`), and `readonly` locks the field (a profile field an identity provider owns, which greentechhub-fastapi's `SettingsViews` marks for IdP sign-ins with "Managed by …" as its help) |
| `str` with `copyable` (v0.20) | the same field with a `gth_copy_button` at the end of its input-group (`gth_form_field(copy=True)`), for a key, URL or ID; usually with `readonly`. Needs `copy_js_url`; ignored on a secret |
| `str` with `secret` | `gth_form_field(type="password")`, always empty, `autocomplete="new-password"`; when a value is saved, "Saved. Leave blank to keep it." and a `<key>.__clear` checkbox |

- `value=None` falls back to `setting.default`. `type` may be a string or an enum (core's `SettingType` is a
  `StrEnum`; a plain `Enum`'s `SettingType.BOOL` also works).
- **Secret settings are write-only.** Pass core's `SECRET_SET` marker (what `Settings.effective()` gives for a
  stored secret) or `None` as the value, never the secret. The input is rendered empty whatever it's given, so even a
  plaintext passed by mistake isn't echoed. The server's save follows one contract (greentechhub-fastapi's
  `SettingsViews` does it for you):
  - a blank field keeps the stored value;
  - `<key>.__clear=true` resets it (`reset_user`/`reset_app`);
  - anything else is the new value (`set_user`/`set_app`, which encrypt it).
- `gth_settings_section` groups fields into a `gth_field_group` (a fieldset, the group as its legend) per
  `setting.group`, in first-seen order, with ungrouped settings first, outside any group. `values` is key → value (core's `Settings.effective(identity)`) and `errors` is key → messages.
  `error` is a banner.
- `layout="rows"` (v0.20, the default) puts each setting's label and help on the left and its control on the right
  once the card is at least 34rem wide (a container query, so a narrow column stacks too), and stacks below that.
  It's CSS grid over each widget's own markup, so ids, aria and the submitted fields don't change.
  `layout="stacked"` keeps every label above its control. `gth_setting_row` lays out a custom control (a button,
  a read-only value) the same way: the label (`for_id` makes it a `<label for>`) and help on the left, the
  `{% call %}` body on the right.
- With `action`, the fields sit in a `<form method="post">` with a submit button. `form_attrs` adds `hx-*`. Without
  it, the caller brings the form. The section's id is `gth-settings-<id>`, the natural `hx-target` for swapping it
  back with a 422.
- The section is a card (`gth_card`'s classes): the title and description in the header, the fields in the body,
  and, with `action`, the submit button right-aligned in the footer. The form wraps the body and the footer.
  `api_tokens_section.html` uses the same shell.

**Profile and password sections.** greentechhub-fastapi's `SettingsViews` adds a Profile section (display name and
email, with its profile hooks) and a Password section (with `change_password`). They need no templates of their own:
the profile's fields are plain `str` settings, the password's are write-only `secret` ones, and both set
`submit_label`, so `settings_section.html` renders them as it is. The playground's /settings shows both.

**Ready-made page (v0.12).** Two templates render a whole settings page from data, so a service writes no settings
markup (greentechhub-fastapi's `SettingsViews` renders them by default):

| Template | Context |
|---|---|
| `settings_page.html` | extends `page.html` (`page_title`, `page_subtitle`); `settings_sections`: a list of sections; optional `settings_intro` text; `settings_nav` (v0.20, default on): the section nav, shown with 2+ sections |
| `settings_section.html` | `section`: one section — the fragment a save response returns (200 + toast, or 422 + errors) |
| `api_tokens_section.html` | `section`: the API tokens section (below), included by `settings_page.html` through the section's `template` |

A section with a `template` key is included through that template instead of `settings_section.html`. That's how
a section that isn't a form of settings fields joins the page.

**API tokens section.** `api_tokens_section.html` is the settings page's "API tokens" section, for personal API
tokens a person creates for their own scripts. greentechhub-fastapi's `ApiTokenViews` supplies its `section`:
- `id`, `title`, `description`, `error` as any section, plus `template: "api_tokens_section.html"`.
- `action`: the create form's POST, with the fields `name`, `scopes` (repeated) and `expires_in_days`.
- `tokens`: `[{id, name, scopes, created_at, expires_at, last_used_at, expired, revoke_url}]`. Each row has a
  Revoke button that opens a `gth_confirm_delete` modal sending `hx-delete` to `revoke_url`.
- `scope_choices` (chips) and `expiry_choices` (a select of days, where `None` reads "Never") with
  `default_expiry_days`. With no `scope_choices` the form says the token can only identify its owner.
- `values` and `errors` re-fill the form after a 422.
- `created` (`{name, token}`) shows the new token once, in a readonly field to copy. There's no copy-button script,
  so it stays CSP-clean.

The section is `gth-settings-<id>` and carries `hx-target`/`hx-swap="outerHTML"`, so a create or revoke response
(the section alone) swaps it in place. The playground's /settings shows it.

`login_page.html` (v0.14) is the same kind of page for local auth. It uses `app.html`'s `layout="auth"`, so a
signed-out visitor sees no app navbar: the brand (logo, swapped per colour mode, or a shield mark without one)
above a sign-in card, the theme toggle in the corner, and a footer with the brand and optional links. It takes
`LoginViews`' context — `error` after a failed sign-in — plus optional `login_url`, `login_title`,
`login_subtitle`, `user_id_label`, `user_id`, `login_help` and `login_links` ([contract](contract.md)). It's a plain
form rather than `gth_form`, so the browser stops an empty submit before `LoginViews`' required fields would answer
FastAPI's JSON 422. Override `{% block footer %}` for a footer of your own. greentechhub-fastapi's `LoginViews` renders
it by default (fastapi v0.11+); with `register_url` set (v0.15) it adds a "No account? Create one" link.

`register_page.html` (v0.15) is its sign-up twin for greentechhub-fastapi's `RegisterViews`, on the same layout with
the same brand header and footer. It posts `user_id`, `password` and `password_confirm`. Each field shows its own
error from `errors` (`{field: [message]}`), with the user ID kept and focus on the password when that's what was
refused. Any other key shows as an inline danger alert. `min_password_length` becomes the password's `minlength` and
an "At least N characters." hint, and `login_url` a "Sign in" link. Options: `register_title`, `register_subtitle`,
`user_id_label`, `register_help`, `register_links` ([contract](contract.md)). `RegisterViews` renders it by default.
With `ask_email` (v0.16, fastapi v0.13's `RegisterViews.ask_email`) it adds an Email field after the user ID
(`type="email"`, required unless `email_optional`), and with `verify_sent` it swaps the form for "Check your email"
plus a "Send it again" link to `verify_resend_url`, for when the service holds sign-in back until the address is
confirmed:

```python
class MyRegisterViews(RegisterViews):
    async def create_user(self, user_id: str, password: str) -> Identity: ...
```

**Password reset and email verification pages (v0.15).** Four more pages on the same layout, for greentechhub-fastapi
v0.12's `PasswordResetViews` and `EmailVerificationViews`, which render them by default:

| Template | Shows |
|---|---|
| `forgot_password_page.html` | a "User ID or email" form posting `identifier` to `forgot_url`. After a request (`sent`), "Check your email" with the same wording whoever asked, so it never says which accounts exist |
| `reset_password_page.html` | the new password and its confirmation, posted to `action` (the link's URL), with `minlength` and per-field errors. `done` gives "Your password has been changed" plus Sign in; `invalid` gives "expired or already used" plus a link to `forgot_url` |
| `verify_email_page.html` | where a confirmation link lands: confirmed plus Sign in, or `invalid` plus a link to `resend_url` |
| `verify_email_resend_page.html` | the forgot form's twin, posting `identifier` to `resend_url` to send the link again |

They build on `gth_auth_card(brand, title, subtitle=None)` (`auth.html`): the brand header and a card headed
"<title> to <service>" around a `{% call %}` body, for any other signed-out page. `login_page.html` gains two
optional links: `forgot_password_url` ("Forgot password?" under the password) and `verify_resend_url` ("Send the link
again" on the error, which `LoginViews` passes when `refuse_sign_in` turns away an unconfirmed address). The contexts
are in the [contract](contract.md).

`layout="auth"` is open to other signed-out pages too: extend `app.html` and `{% set layout = "auth" %}` at the top
level, then fill `{% block content %}` (`.gth-auth` centres it).

A section is a mapping (or object) shaped like `gth_settings_section`'s parameters: `id`, `title`, `settings`, and
optionally `values`, `errors`, `error`, `action`, `description`, `submit_label`, `form_attrs`, `layout`. With an `action` and no
`form_attrs`, the form posts over htmx and swaps the section in place (`hx-post` = action, `hx-target` =
`#gth-settings-<id>`, `hx-swap="outerHTML"`). Sections are stacked rather than tabbed, so a
`/settings#gth-settings-<id>` link lands on its section and a 422 is never hidden in a closed tab.

With two or more sections, `settings_page.html` lists them in a nav (v0.20): plain links to each section's anchor,
named by its `title` (or its `id`, humanised), sticky beside the sections from 992px and a sideways-scrolling row of
pills above them below that. No script, so the links keep working across a section's htmx swap. Pass
`settings_nav=False` to hide it.

```python
templates.TemplateResponse(request, "settings_page.html", {
    "page_title": "Settings",
    "settings_sections": [{"id": "preferences", "title": "Preferences", "settings": preference_settings,
                           "values": effective, "action": "/settings/preferences"}],
})
```

The server side of that form, with core (render `settings_section.html` with the section, plus `errors`):

```python
form = await request.form()
errors = {}
for setting in preference_settings:
    try:
        await settings.set_user(identity, setting.key, registry.coerce(setting.key, form.get(setting.key, "")))
    except ValueError as exc:
        errors[setting.key] = [str(exc)]
# 422 + the section re-rendered with errors, or 200 + the section + HX-Trigger toast
```

The playground's `/settings` page runs this flow through the two templates, with dicts standing in for core's
definitions. Its "API token" preference is a secret: it keeps only "saved", never the text.

### Notification centre (v0.15)

A navbar bell with a live unread count, a dropdown panel and a full page, for greentechhub-fastapi's
`NotificationViews` (fastapi v0.12+), or any framework passing the same data. No gth JS: htmx and Bootstrap do it.

```jinja
{# notifications.html #}
gth_notification_item(n, next_url=None)
gth_notification_list(notifications, empty_message="You're all caught up.", next_url=None)
gth_mark_all_read(url, next_url=None, button_class="btn btn-sm btn-outline-secondary")
gth_notification_bell(url="/notifications", label="Notifications", badge_url=None, panel_url=None)
```

- A notification `n` is a dict in `toast()`'s message shape plus its state: `message`, `kind`, `title`, `icon`,
  `action_label`, `action_url`, `created_at`, `read` and `read_url`. That's what `NotificationViews` passes, built from
  core's `Notification`. The kind picks the toast's icon. An unread item gets an accent edge and dot, a visually
  hidden "Unread:", and a "Mark read" button. `created_at` uses the `datetime` filter when it's installed, so it
  follows the viewer's date and time preferences. A `javascript:` action URL isn't linked.
- **Marking read.** "Mark read" and "Mark all read" are forms that POST `read_url` / `mark_all_url` with htmx
  (`hx-swap="none"`, with `next` blanked). The server answers 204 with `HX-Trigger: {"gth:notifications":
  {"unread": n}}`, and everything showing notifications listens for that event: the bell's badge, the open panel and
  the page's list each re-fetch themselves. Without htmx the forms post `next` (the page you're on) and the server
  redirects back.
- **The bell.** Pass `notifications_url` to the shell (a context key, or a global). With a signed-in
  `current_user`, `gth_navbar` puts `gth_notification_bell(notifications_url)` before the user menu, in both
  layouts. Its badge is `gth_nav_badge`'s live kind (`{url}/badge`, on load and on `gth:notifications`). Its
  dropdown loads `{url}/panel` each time it opens. Those two are greentechhub-fastapi's routes; an adapter whose
  routes differ passes `notifications_badge_url` / `notifications_panel_url` to the shell, or `badge_url=` /
  `panel_url=` to the macro (v0.16). greentechhub-fastapi's `notifications_nav_item()` gives a sidebar or navbar
  link with the same live badge.

| Template | Context |
|---|---|
| `notifications_page.html` | extends `page.html`: `page_title`, `notifications`, `unread_count`, `unread_only`, `page_url`, `mark_all_url`. The header has an All / Unread switch (`?unread=1`) and "Mark all read" while anything is unread |
| `notifications_panel.html` | the bell's dropdown, a partial with the same context: a header with "Mark all read", the list and a "See all" link to `page_url` |
| `notification_badge.html` | `count`: nothing at 0 (so the badge disappears), `99+` above 99 |

### Permission-filtered nav and the user menu

`nav_items` is built once, at startup, so permissions are checked per request: `app.html` filters the list through
the `nav_visible` global before the navbar, sidebar and command palette see it.

```python
# navigation.py
NavItem.required_permission  # optional permission string, e.g. "settings.manage"; required_scope still works
greentechhub_ui.navigation.filter_by_scope(nav_items, current_user, granted=None) -> list[NavItem]
```

An item with `required_permission` (or the older `required_scope`) is:

- hidden from anonymous viewers (`current_user` is None);
- shown to any signed-in viewer when `granted` is None, which is the old behaviour for services that haven't opted in;
- otherwise shown only when `granted` holds the permission. `granted` is the viewer's permission strings, e.g.
  greentechhub-core's `RoleResolver.granted()`.

A group left with no children (and no url of its own) is dropped. Breadcrumbs aren't filtered.

```jinja
{# navbar.html #}
gth_navbar(..., user_menu_items=None, logout_url=None, granted=None, notifications_url=None,
           user_display_name=None, csrf_token=None)
```

With `csrf_token` (v0.17), the Log out form carries it as a hidden `csrf_token` field, for greentechhub-fastapi's
`LoginViews.logout_csrf`. `app.html` passes it, and also puts it on `<body>` in `hx-headers` for every htmx request
(see [docs/contract.md](contract.md)).

With `current_user` set, the navbar ends with a user menu, in both layouts: the user's name, then
`user_menu_items` (NavItems, permission-filtered the same way), then a divider and **Log out**, a button in a
`<form method="post" action="{logout_url}">`, matching greentechhub-fastapi's `LoginViews` `POST /logout`. Without
items or `logout_url` it shows just the name. `app.html` passes these from the context keys of the same names (see
[docs/contract.md](contract.md)). The menu is in the navbar rather than the sidebar footer, so it's in the same place
in both layouts and the icon rail can't hide it; `{% block sidebar_extra %}` stays free for the service.

The name (v0.15) is `user_display_name` when it's set (greentechhub-fastapi v0.12's profile passes it), else the
`username`, else the part of the `email` before the `@`. An avatar of its initials stands in front of it: the first
letters of the first and last words, so "Ada Lovelace" is AL and "admin" is A. It's on the brand accent and hidden
from screen readers, which read the name itself. A user with no name at all shows "Account" with the person icon.

The playground has no real sign-in: impersonate a persona (anonymous, viewer, admin or authentik) on `/personas` to see both;
the authentik persona's Settings › Profile shows read-only, IdP-managed fields.
A permission-gated page sends you there with `?next=`, and the user menu's "Switch persona" leads back.

### Role assignments

Two templates render a role-assignment admin page from data, over greentechhub-core's `GrantStore` (in-app role
grants per user). greentechhub-fastapi's `RoleAdminViews` renders them by default:

| Template | Renders |
|---|---|
| `roles_page.html` | extends `page.html` (`page_title`, `page_subtitle`) and includes the section |
| `roles_section.html` | `<section id="gth-roles">`: an Assign form, then a table with one row per user — their roles as chips with Save, and Remove through `gth_confirm_delete`. Every save or remove returns this section |

| Context | |
|---|---|
| `roles_url` | base url: `POST` it to assign; `POST` / `DELETE` `<roles_url>/<subject>` (urlencoded, `/` too) to set or remove a user's roles |
| `roles_assignments` | `[{"subject", "roles": [role names]}]` |
| `roles_options` | `[{"value", "label"}]` — the service's roles |
| `roles_error` | optional banner |
| `roles_form` | optional `{"subject", "roles", "errors": {"subject"/"roles": [messages]}}`, echoing the Assign form on a 422 |
| `roles_title` | optional heading (default "Role assignments") |

- `hx-target="#gth-roles"` and `hx-swap="outerHTML"` sit on the section, so the forms and the confirm modal's
  `hx-delete` all swap it whole.
- Save sets a user's roles to exactly the checked chips. Each row's chips get their own id prefix (`gth_chips(id=)`).
- Roles from directory groups or `ROLE_BOOTSTRAP` aren't grants, so they aren't listed; the section says so.

The playground's `/roles` page (impersonate the admin on `/personas`; going there signed out takes you to pick one)
runs this flow over an in-memory stand-in for a
`GrantStore`.

### Audit log (v0.17)

`audit_page.html` renders an audit log from data, over greentechhub-core's `AuditStore`. greentechhub-fastapi's
`AuditViews` renders it by default. It extends `page.html` (`page_title`, `page_subtitle`), then shows a filter row
as a plain GET form, a table of entries newest first, and an "Older entries" button.

| Context | |
|---|---|
| `audit_url` | the page's own url, the filter form's action |
| `audit_filters` | `{"actor", "action", "on_or_before"}` as submitted (`""` when unset); the form keeps them, with a Clear link while any is set |
| `audit_entries` | `[{"at" (a datetime), "actor" (None for the system), "action", "target" ("type:id" or None), "summary"}]`, newest first |
| `audit_next_url` | the older page's url, keeping the filters, or None |
| `audit_actions_help` | optional hint under the action field |

- `at` shows through the `datetime` filter inside a `<time datetime>`. A missing actor shows as "System".
- Empty, it says "Nothing has been recorded yet.", or "No entries match these filters." while filtered.
- "Older entries" is a `gth_table_load_more` row (`select="#gth-audit-rows > tr"`): it fetches `audit_next_url` and
  swaps itself for that page's rows, which end with their own "Older entries" row, so older entries pile up under
  the first page. The server renders the older page in full as before.

The playground's `/audit` page (admin only, like `/roles`) runs this flow over core's `InMemoryAuditStore`.

### Timeline (v0.20)

`gth_timeline` is an activity feed: newest first, grouped by day, with an icon and tone per kind of action. It takes
the rows greentechhub-fastapi's `AuditViews` passes, or any list of the same shape.

```jinja
{% from "timeline.html" import gth_timeline, gth_timeline_page %}
{{ gth_timeline(entries, next_url=next_url, kinds={"sync": ("arrow-repeat", "good")}, empty_message="No activity yet.") }}
{# a "Load older" response: the next page alone, with its own button #}
{{ gth_timeline_page(entries, next_url=next_url, kinds=kinds) }}
```

| Entry key | |
|---|---|
| `at` | a datetime; the day heading and the time follow the viewer's `locale.*` settings |
| `actor` | who did it, or none for the system, shown as "System" |
| `action` | the dotted action (`auth.signed_in`); its first word picks the icon and tone |
| `target` | optional `"type:id"` text |
| `summary` | the line to show; the action when it's empty |

- `kinds` maps an action's first word to `(icon, tone)`, merged over the defaults: `auth` (sign-in icon, info),
  `roles` (people, brand) and `settings` (sliders, neutral). Anything else gets a neutral dot. Tones are `gth_badge`'s.
- Each time is `|relative_time` ("5 minutes ago") inside `<time datetime>`, with the full date and time as its title.
  It's rendered on the server, with no script, so it's CSP-clean. It renders without `install()` too, showing the raw
  values.
- With `next_url`, a "Load older" button (`gth_pagination`) fetches the next page. Answer it with `gth_timeline_page`,
  which brings its own button for the page after. `AuditViews` gives a full page at `audit_next_url`, so a service
  serving a feed answers "Load older" from a route of its own. The playground's `/data#timeline` does this.
- With no entries, `gth_empty_state(empty_message)`.

### Activity page (v0.21)

`activity_page.html` is the audit log as an activity feed: `audit_page.html`'s context, shown as a `gth_timeline`.
greentechhub-fastapi's `AuditViews` renders it with `page_template = "activity_page.html"`, typically with
`permission=None` for a local single-user app, where it's the app's activity page:

```python
activity = AuditViews(templates=templates, permission=None)
activity.url, activity.title, activity.page_template = "/activity", "Activity", "activity_page.html"
register_audit(app, settings, store=store, views=activity)
```

| Context | |
|---|---|
| `audit_url` | the page's own url, the filter form's action |
| `audit_filters` | its `action` is the "Show" filter's value (an action, or a prefix ending in `.`); a Clear link while it's set |
| `audit_entries` | as for `audit_page.html`, newest first |
| `audit_next_url` | the older page's url, keeping the filters, or None |
| `activity_kinds` | optional `{first word of an action: (icon, tone)}`, merged over `gth_timeline`'s defaults and these: `jobs` (hourglass, info), `scan` (search, info), `plan` (list-check, brand), `library` (collection, good) |
| `activity_filter` | optional `False`: no filter form |

- The entries are `gth_timeline_page`'s: grouped by day, relative times, "System" for no actor.
- "Load older" fetches `audit_next_url`, the next page rendered in full, and picks its entries out with
  `hx-select="#gth-activity-feed > *"`. That swaps the button for the older page's day groups and its own "Load
  older", so the server needs no fragment route (unlike a bare `gth_timeline`).
- Empty, it says "No activity yet.", or "Nothing matches this filter." while filtered.

The playground's `/activity` page runs this flow over core's `InMemoryAuditStore`, with no persona needed.

### Job status (v0.21)

`gth_job_status` shows a background job: its progress while it runs, Pause / Resume and Cancel, then its result.
It's what greentechhub-fastapi's `JobViews` renders (`job_status.html`) over greentechhub-core's `JobRunner`, and
any server can answer the same shape.

```jinja
{% from "jobs.html" import gth_job_status, gth_job_state_badge %}
{{ gth_job_status(job, poll_url="/jobs/" ~ job.id, pause_url=..., resume_url=..., cancel_url=...,
    poll_every="1s", id=None, result_link=None) }}
```

| `job` key | |
|---|---|
| `id` | names the element, `gth-job-<id>` (or pass `id`) |
| `label` | the heading, and the progress bar's accessible name |
| `state` | `queued`, `running`, `paused`, `succeeded`, `failed` or `cancelled`, shown as a badge (`gth_job_state_badge`) |
| `done`, `total` | the counts: "3 of 12"; `total` None is an indeterminate bar |
| `message` | what it's doing now (a file name), one truncated line |
| `result` | once it succeeded: `badges` (`gth_result_panel`'s pairs), `problems` and `link` are shown when present |
| `error` | a failed job's message |

- **While active** it polls `poll_url` every `poll_every` and swaps the answer's `.gth-job-body` into itself
  (`hx-select`, `innerHTML`). The element is never replaced, so it stays one `aria-live` region. The running part is
  `aria-live="off"`, so each poll isn't announced; the finished result is. Polling stops when the server answers
  **286** (`JobViews` does, once the job is finished) or leaves `poll_url` out.
- The buttons post to their url and swap the same way, with `hx-disabled-elt`. Pause shows while running, Resume
  while paused, Cancel whenever `cancel_url` is given. Each is left out without its url.
- **Finished:** a `gth_result_panel` headed by the label, with the result's badges, problems and link (or
  `result_link`). A failed job shows its error as a danger alert, and a cancelled one gets a "Cancelled" badge.
- `job_status.html` is the partial `JobViews` renders: `job`, `poll_url`, `pause_url`, `resume_url`, `cancel_url`,
  `poll_every`, and optionally `job_result_link`. `jobs_page.html` lists recent jobs (`jobs`, each with
  `status_url`) in a table: state badge, progress, start and finish times.

A service's "start" route answers with the partial (`JobViews.status_response`), which starts the polling:

```html
<button hx-post="/scan" hx-target="#scan-status" hx-swap="innerHTML">Scan music</button>
<div id="scan-status"></div>
```

The playground's `/data#job-status` runs this flow over a fake scan.

### Folder picker (v0.21)

`gth_folder_picker` is a folder path field with a "Browse…" modal: breadcrumbs, drive roots, a hidden-folders
switch and "Choose this folder". It's meant for a local app's source, quarantine or library folders. The browser is
server-rendered by greentechhub-fastapi's `FolderPickerViews` over greentechhub-core's `list_folders`, and
navigates with htmx. Behaviour is in `static/js/folder-picker.js` (`folder_picker_js_url`).

```jinja
{% from "folder_picker.html" import gth_folder_picker %}
{{ gth_folder_picker("library", "Library folder", browse_url="/folders", value=form.library,
    errors=errors.library, help_text="Where your music lives", placeholder="D:/Music", id=None, title=None) }}
```

- The path is an ordinary text input, so it can be typed, pasted or browsed to. Browse opens at the typed path, or
  at the roots ("This computer": the drive letters on Windows) when it's empty. It requests
  `browse_url?path=<the input's value>&target=<its id>`.
- **"Choose this folder"** fills the input, fires `input` and `change`, closes the modal and returns focus to the
  input. It's disabled at the roots and on a folder with an error.
- The modal is moved to `<body>` on first open, so the browser's controls never sit inside your form (or a modal
  it's in). The modal is titled `title`, by default "Choose <label>".
- Label, help and errors are wired like `gth_form_field`'s (`aria-describedby`, `aria-invalid`).
- **Keyboard:** ↑/↓ and Home/End move between folders, and Enter opens one. Backspace or Alt+↑ goes up. After each
  move focus lands on the first folder, or on the switch when that's what changed. Esc closes the modal.
- The chosen path arrives as plain text, so validate it on submit (`list_folders(path, roots=...)` and its `error`).
- It browses the **server's** folders. Those are the user's own only while the app runs on their machine (a local
  app). A hosted app that works on the user's files needs the browser-side approach in TODO.md (File System Access
  handles, Chromium only), or a local agent.

`gth_folder_browser(listing, browse_url, target=None, show_hidden=False, roots_label="This computer")` is the modal
body: `folder_browser.html` renders it with `FolderPickerViews`' context. `listing` is fastapi's `listing_dict`:

| `listing` key | |
|---|---|
| `path`, `at_roots` | the folder shown; `at_roots` (path None) lists the roots |
| `parent` | where Up goes; None at a root, where Up goes back to the roots |
| `breadcrumbs` | `[{label, path}]` from the root down, after a "This computer" crumb |
| `entries` | `[{name, path, hidden}]`; each is a button that opens it (`hx-get`, keeping `target` and the switch) |
| `hidden_count` | "2 hidden folders not shown." while the switch is off |
| `truncated` | "Showing the first N folders." |
| `error`, `error_message` | a warning alert with the message; no list, and Choose disabled |

The playground's `/forms#folder-picker` runs this over a made-up tree, with a locked folder and a drive that isn't
ready.

### Error pages (v0.17)

`403.html`, `404.html` and `500.html` extend `error_page.html`, which extends `page.html`: the service's own shell
(navbar or sidebar), a header (`error_title`), the status code, a message and the next step. Every variable is
optional, so each renders with nothing but `install()`'s globals.

| Context | |
|---|---|
| `error_message` / `error_detail` | override the page's own copy (e.g. "No such stock.") |
| `error_reference` | shown as "Reference: …" — a request id, so a report can be matched to the logs |
| `home_url` | the "Go to the home page" link (default `/`) |
| `login_url` | 403 only: a signed-out visitor (`current_user` none) also gets "Sign in", with `?next=` the current path |
| `current_path` | 500 only: a "Try again" link back to it (ui_context supplies it per request) |

Another status: `{% extends "error_page.html" %}` and set `error_code`, `error_title`, `error_message` (and
`error_detail`) at the top, or override `{% block error_actions %}`.

**FastAPI** — greentechhub-fastapi's `register_error_pages` (v0.17) answers browser page requests with the pages,
and leaves API and htmx requests to the defaults: JSON, and htmx's own error handling. An htmx swap of a whole page
into a fragment target is never wanted.

```python
from greentechhub_fastapi import register_error_pages

register_exception_handlers(app)
register_api_error_handlers(app)          # /api keeps the {code, message, details} envelope
register_error_pages(app, settings, templates=templates, api_prefix="/api")
```

- **Which requests get a page:** one that accepts `text/html`, isn't htmx and isn't under `api_prefix`.
- **403 and 404:** an `HTTPException` or a core `ApplicationError` with status 403 or 404 renders `403.html` /
  `404.html`, with the error's own message as `error_message` when it has one, plus `home_url` and `login_url`.
- **500:** any other exception renders `500.html` from a minimal, failure-proof context: `error_reference` (the
  request id), `current_path`, `home_url` and `csp_nonce`. No context processors run, since they may need the
  database that just failed. If even that fails, the response is a plain-text 500. The exception is still logged.

The playground wires exactly this (`/feedback#error-pages` links to each page).

**Django** — nothing to wire: `django.views.defaults` renders `404.html`, `403.html` and `500.html` (when
`DEBUG = False`) through the configured template engine, so with gth-ui's template directories in the Jinja2
backend's `DIRS` and `install()` in its `environment` callable (for `brand` and the nav), the defaults use these
pages. The 500 handler passes no context and no request, which these templates are built for.
