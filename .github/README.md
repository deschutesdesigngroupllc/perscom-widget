<p align="center"><img src="../art/header.png" alt="Logo"></p>

<div align="center">

# The Official PERSCOM Widget

The PERSCOM Widget offers a simple and effective way to integrate your PERSCOM.io data externally into various websites and content management systems.

![GitHub Release](https://img.shields.io/github/v/release/deschutesdesigngroupllc/perscom-widget?display_name=release)
![GitHub License](https://img.shields.io/github/license/DeschutesDesignGroupLLC/perscom-widget)
[![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat&logo=slack&logoColor=white)](https://perscom.io/slack)
</div>

## Introduction

By using a straightforward HTML code snippet, the widget can elegantly render and present your data in a non-intrusive manner. Further, the widget can be fully customized using CSS to seamlessly blend with your website's aesthetics.

## Getting Started

The following widgets are available. Set the `data-widget` attribute to the value shown.

| Widget         | `data-widget`    |
| -------------- | ---------------- |
| Awards         | `awards`         |
| Calendar       | `calendar`       |
| Forms          | `forms`          |
| Positions      | `positions`      |
| Qualifications | `qualifications` |
| Ranks          | `ranks`          |
| Roster         | `roster`         |
| Specialties    | `specialties`    |

See the [Widgets guide](https://docs.perscom.io/integrations/widgets) for previews, API key recommendations, and advanced usage.

## Documentation

Visit our documentation [here](https://docs.perscom.io) to get started.

## Usage

Paste the following HTML code snippet into a website of your choice, making sure to replace `APIKEY` with a live API key. The key is visible in your page source, so create a dedicated key limited to `view` scopes.

```html
<!-- Place this code where you want the widget to appear on your website. -->
<!-- Replace APIKEY with your actual API key. -->

<div id="perscom_widget_wrapper">
    <script
        id="perscom_widget"
        data-apikey="APIKEY"
        data-widget="roster"
        data-dark="false"
        src="https://widget.perscom.io/widget.js"
        type="text/javascript"
    ></script>
</div>
```

### Attributes

| Attribute     | Required | Description                                               |
| ------------- | -------- | --------------------------------------------------------- |
| `data-apikey` | Yes      | The API key the widget uses to load your data.            |
| `data-widget` | Yes      | Which widget to show, from the table above.               |
| `data-dark`   | No       | Set to `true` to use the dark theme. Defaults to `false`. |

Keep the `perscom_widget_wrapper` and `perscom_widget` IDs exactly as shown. Only one widget can be embedded per page.

### Navigating Programmatically

The widget listens for `widget:navigate` messages, so you can switch views without reloading the page:

```javascript
window.postMessage({ type: 'widget:navigate', path: 'calendar' }, '*');
```

`path` is a `data-widget` value, or `forms/{id}` to open a single form.

## Example

A live demo of the widget can be viewed [here](https://deschutesdesigngroupllc.github.io/perscom-widget/). This demo uses data straight from our demo organization available at [https://demo.perscom.io](https://demo.perscom.io).

## Local Development

Requires [Node.js](https://nodejs.org/) and npm.

```bash
git clone https://github.com/DeschutesDesignGroupLLC/perscom-widget.git
cd perscom-widget
npm install
cp .env.example .env
```

Set `API_URL` in `.env` to the widget endpoint of the PERSCOM instance you are developing against (for example `https://api.perscom.io/v2/widgets/`), then use:

```bash
# Start the development server on port 8080
npm run dev

# Build the production bundle to dist/widget.js
npm run build

# Format the source with Prettier
npm run format
```

## Contributing

Please see [here](../.github/CONTRIBUTING.md) for more details about contributing.

## License

The PERSCOM Widget is open-source software licensed under the [MIT License](../LICENSE.md).
