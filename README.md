[![CodeFactor](https://www.codefactor.io/repository/github/liturgical-calendar/examples/badge)](https://www.codefactor.io/repository/github/liturgical-calendar/examples)

# Example implementations of the Liturgical Calendar API

A few examples of how to render a calendar, create an App, or create a widget, using the data from the Liturgical Calendar API and using different programming languages and web frameworks.
These examples all require a local instance of the Liturgical Calendar API to be running, for example on port 8000.

> [!TIP]
> **Launching a local instance of the Liturgical Calendar API**
>
> **Docker**
>
> This can be easily achieved using docker via the
> [Dockerfile](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/blob/development/Dockerfile)
> provided by the Liturgical Calendar API repository:
>
> ```console
> docker build -t liturgy-api https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI.git#development
> docker run -p 8000:8000 -d liturgy-api
> ```
>
> You may change to a different port if you prefer, for example `-p 9000:8000` (the port on the right hand side is the port inside the docker container and must be set to 8000).
>
> **PHP builtin server**
>
> If you have PHP >= 8.1 installed, you can git clone the [Liturgical Calendar API repo](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI.git)
and launch a local instance of the API from the repo folder with:
>
> ```console
> PHP_CLI_SERVER_WORKERS=2 php -S localhost:8000
> ```
>
> If you use VSCode, you can type <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>B</kbd> and select the `php-server` "build" task to launch the API.

## [Fullcalendar](https://litcal.johnromanodorazio.com/examples.php?example=FullCalendar)

A [Fullcalendar](https://github.com/fullcalendar/fullcalendar) rendering of Liturgical events from the Liturgical Calendar API.
This example uses the ES module published at `https://cdn.jsdelivr.net/npm/@liturgical-calendar/components-js@2.12.0/+esm`,
and is built on its `CalendarControls` meta-component, which bundles the rite select, the calendar select and the API request
options form controls, wires them to each other and to the API client, renders the API's messages, and dispatches the initial
fetch. The example itself is left with the part no component can supply: transforming the fetched data into Fullcalendar events
and constructing the `Calendar`. It uses `CalendarControls` rather than `CalendarViewer` because the latter's mandatory
`calendar` slot holds a `WebCalendar`, which a Fullcalendar page has no use for.

This example also implements bootstrap for some basic CSS styling.

No need for `node` or `yarn` or `pnp`! All javascript is imported as ES modules right in the browser.

To use your local instance of the API, set the API url in `fullcalendar/script.js` by passing it as a parameter to `ApiClient.init('http://localhost:8000')`,
then open `fullcalendar/month-view.html` in your browser.
The API requires a client key: `ApiClient.init()` is given `{ clientKey: ... }` (the page's `ExamplesClientKey` global when it defines one, otherwise
the placeholder `YOUR_CLIENT_KEY`). Get your own public client key from the developer dashboard, and never put a secret system key in browser code.
If you are using VSCode, the easiest way to do this is to install the recommended `ms-vscode.live-server` (Live Preview by Microsoft),
then select `fullcalendar/month-view.html` and launch the Live Preview task (<kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>P</kbd>,
then type "Live Preview" and choose "Live Preview: Show Preview (External Browser)").

## [Javascript](https://litcal.johnromanodorazio.com/examples.php?example=JavaScript)

A simple rendering of a calendar with Liturgical events from the Liturgical Calendar API.
This example uses the ES module published at `https://cdn.jsdelivr.net/npm/@liturgical-calendar/components-js@2.12.0/+esm`,
and is built on its `CalendarViewer` meta-component, which bundles the rite select, the calendar select, the API request options
form controls and the web calendar, wires them to each other and to the API client, renders the API's messages, and dispatches
the initial fetch.
This example also implements Bootstrap for some basic CSS styling.

To use your local instance of the API, set the API url in `javascript/main.js` by passing it as a parameter to `ApiClient.init('http://localhost:8000')`,
then open `javascript/index.html` in your browser.
The API requires a client key: `ApiClient.init()` is given `{ clientKey: ... }` (the page's `ExamplesClientKey` global when it defines one, otherwise
the placeholder `YOUR_CLIENT_KEY`). Get your own public client key from the developer dashboard, and never put a secret system key in browser code.
If you are using VSCode, the easiest way to do this is to install the recommended `ms-vscode.live-server` (Live Preview by Microsoft),
then select `javascript/index.html` and launch the Live Preview task (<kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>P</kbd>,
then type "Live Preview" and choose "Live Preview: Show Preview (External Browser)").

## [PHP](https://litcal.johnromanodorazio.com/examples.php?example=PHP)

A simple rendering of a calendar with Liturgical events from the Liturgical Calendar API, using PHP to make a cURL request to the Liturgical Calendar API.
This example makes use of the composer package `liturgical-calendar/components`, which takes care of building the Calendar select,
the API request options form controls, and the web calendar.
This example also implements Bootstrap for some basic CSS styling.

The example also renders a rite select. The Ambrosian rite has no national tier and its four sees — Bergamo,
Lugano, Milano and Novara — render as a flat diocese list with no nation select. Its reformed Missal fixes
Epiphany, Ascension and Corpus Domini in its own books, and does not establish the Eternal High Priest at all,
so those four request parameters are disabled under it; its calendar begins in 1976. Changing the rite submits
the form, because the diocese list is rebuilt server-side.

This example requires `liturgical-calendar/components` `^4.3`.

The PHP example runs on the server, so it can hold a secret system API key: set `LITCAL_API_KEY` in its environment (or in `.env`) and it is sent to the API
as the `X-Api-Key` header. The key is never printed into the page. Without it, no key is sent.

In order to view the example, first run `composer install` in the `example/php` folder.
Then ensure you have copied the `.env.example` file to `.env` or `.env.development` or `.env.local`,
with `APP_ENV` set to `development` and `API_PORT` set to the port that your local instance of the Liturgical Calendar API is running on.

Then you can run `php -S localhost:3000 -t .` from the `example/php` folder (you can change port 3000 to any port you prefer to use),
and finally navigate to `localhost:3000` in your browser.

If you are using VSCode, you can type <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>b</kbd> and select the `php-server` "build" task to launch the example in your browser.

# Adding examples

Would you like to contribute an example to this repository? Feel free to do so!
We would be pleased to showcase yet another way of using / rendering data from the Liturgical Calendar API.
Feel free to fork this repo, hack away, and open a Pull Request.
