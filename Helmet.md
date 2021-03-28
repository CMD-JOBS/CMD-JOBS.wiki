**Als webdeveloper probeer je een zo goed mogelijke ervaring te creëren voor de gebruiker. Je moet alleen niet de mísbruiker van je site uit het oogverliezen, de hacker. **
**De veiligheid van je site vind ik namelijk net zo belangrijk als de user experience. En wij webdevelopers vergeten dat nog wel eens. Daarom ben ik mij gaan focussen op het volgende topic: **

_Helmet can help protect your app from some well-known web vulnerabilities by setting HTTP headers appropriately._

Helmet is een package die je kunt installeren voor je Express creaties om verschillende HTTP settings en informatie te blokkeren en/of af te schermen voor mensen met kwade bedoelingen. 

Helmet is vrij gemakkelijk te installeren. Je kunt er namelijk voor kiezen om alle settings aan Helmet over te laten. Zo heb je maar 2 regels code nodig om Helmet te gebruiken:

Haal Helmet op in je Express app
```js
const helmet = require("helmet");
```

Laat Helmet zijn werk doen in je app met:
```js
app.use(helmet());
```

Omdat ik mij natuurlijk goed verdiep in dit topic heb ik alle 12 verschillende settings onderzocht waar Helmet uit bestaat:

1. Content-Security-Policy
Deze setting maakt het moeilijker om data injecties aanvallen te kunnen doen in je app. Met deze injecties zou de aanvaller door middel van scripts verschillende dingen kunnen omzeilen in je app.
https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

2. Expect-CT
Deze setting helpt bij het checken van web certificaten zoals SSL. Deze certificaten worden dus grondiger gecontroleerd.
https://developer.mozilla.org/en-US/docs/Web/Security/Certificate_Transparency

