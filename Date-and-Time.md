# How to use 

## Using DevTeam.Time

Choose the representation according to what the value means.

| Application value                            | Representation                                                                       | Example                                                         |
| -------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| Absence day or selected calendar cell        | ISO calendar date in JavaScript and JSON, preferably `DateOnly` in new .NET models | `2026-12-21`                                                  |
| Event start, event end or creation timestamp | UTC instant in storage and JSON, local date and time on screen                       | `2026-12-21T14:30:00Z` displays as 15:30 in Brussels that day |
| A recurring time of day                      | Keep a clock value until a date and time zone are known                              | `09:00`                                                       |
| Today for the current user                   | `CalendarTime.Today` in Razor or `DtTime.today()` in JavaScript                  | Used for calendar defaults                                      |

### Application setup

`Program.cs` registers MVC integration with `.AddDevTeamTime(builder.Configuration)`. `ApplicationDbContext.ConfigureConventions` calls `UseDevTeamTime()` for EF Core UTC handling. Supply UTC values for timestamp properties. Existing absence requests accept ISO calendar days for legacy `DateTime` properties because `DevTeam:Time:AcceptLegacyCalendarDates` is enabled. The converter reads these as midnight UTC.

The `DevTeam:Time` section in `appsettings.json` defines the default culture, supported cultures and fallback time zone. The browser script supplies the user's time zone. Culture controls the display pattern independently of time zone.

Both layouts import the DevTeam tag helpers, put `dt-time` on the root HTML element and render the shared assets.

```cshtml
@addTagHelper *, DevTeam.Time.Mvc
<html lang="en" dt-time>
<head>
    <partial name="_DevTeamTime" />
</head>
```

The partial loads the stylesheet, then the deferred scripts `DevTeam-time.js` and `DevTeam-date-field.js`. Run dependent initialization after those scripts execute. Load jQuery before the date-field script when using its `.val()` integration.

### Rendering values in Razor

```cshtml
@using DevTeam.Time.Mvc
@inject DevTeam.Time.UserTime CalendarTime

@Html.CalendarDate(CalendarTime.Today)
@Html.LocalDateTime(Model.CreationDate)
@Html.LocalDate(Model.CreationDate)
```

Use `CalendarDate` for a calendar day. Use `LocalDateTime` for an instant or `LocalDate` when only its date in the user's zone should appear.

### Editing dates and times

Use `<input type="date">` for an absence day and `<input type="datetime-local">` for an event timestamp. The field script enhances existing and dynamically inserted inputs. For an edit form, initialize a date field with an ISO day in `value`. Initialize a date-time field from its stored UTC timestamp using `data-dt-utc`.

```cshtml
<input type="date" id="absenceDay" value="2026-12-21" />
<input type="datetime-local" id="eventStart"
       data-dt-utc="@Model.Event.StartDate.ToString("O")" />
```

The following calls work in an external JavaScript file after field initialization.

```javascript
const day = document.getElementById("absenceDay");
DtDateField.set(day, "2026-12-21");
const isoDay = DtDateField.value(day);

const start = document.getElementById("eventStart");
DtDateField.set(start, "2026-12-21T14:30:00Z");
const utcStart = DtDateField.value(start);
```

The enhanced field's DOM `value` contains the displayed text. Use `DtDateField.value(input)` or jQuery `.val()` for request payloads. Validate before posting. An empty or invalid field can return an empty string. Local times in a daylight-saving gap or repeated hour require the user to select an unambiguous time.

### Formatting text and processing ranges in JavaScript

| Task                                               | API or project example                                                                                                |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Display an absence day in a label                  | `label.textContent = DtTime.formatDate(isoDay)`                                                                     |
| Display an event timestamp                         | `label.textContent = DtTime.formatDateTime(utcStart)`                                                               |
| Format dynamically inserted markup                 | Insert `<time data-dt-date="2026-12-21"></time>` or `<time data-dt-utc="2026-12-21T14:30:00Z"></time>`            |
| Parse typed date text using the configured culture | `DtTime.parseDate(text)` returns an ISO day or an empty string                                                      |
| Prepare a local ISO edit value from an instant     | `DtTime.toLocalIso(utcStart)`                                                                                       |
| Set both ContextMenu fields from a calendar cell   | `setContextMenuDate(isoDay)` in `wwwroot/js/contextmenu.js`                                                       |
| Collect the inclusive absence range                | `getContextMenuDates()` uses the project's `getDates(start, end)` helper. A blank end selects the start day alone |

Keep absence days as ISO strings through selection and submission. For range arithmetic the shared helper advances UTC calendar days. Combining ISO date parsing with local date getters can shift a selected day or skip the final day across a clock change.
