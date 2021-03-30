# <img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/banner_helmet.svg" width="100%" alt="banner">

**Als webdeveloper probeer je een zo goed mogelijke ervaring te creëren voor de gebruiker. Je moet alleen niet de mísbruiker van je site uit het oogverliezen, de hacker.**
**De veiligheid van je site vind ik namelijk net zo belangrijk als de user experience. En wij webdevelopers vergeten dat nog wel eens. Daarom ben ik mij gaan focussen op het volgende topic:**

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


***



Omdat ik mij natuurlijk goed verdiep in dit topic heb ik alle 12 verschillende settings onderzocht waar Helmet uit bestaat:

 ### 1. Content-Security-Policy
Deze setting maakt het moeilijker om data injecties aanvallen te kunnen doen in je app. Met deze injecties zou de aanvaller door middel van scripts verschillende dingen kunnen omzeilen in je app.
> https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

### 2.  Expect-CT
Deze setting helpt bij het checken van web certificaten zoals SSL. Deze certificaten worden dus grondiger gecontroleerd.
> https://developer.mozilla.org/en-US/docs/Web/Security/Certificate_Transparency

### 3. Referrer-Policy
Deze setting zorgt ervoor dat de informatie van een request is afgeschermd. Zoals de gegevens van een vorige pagina. Of van een afbeelding die wordt opgehaald van een ander adres. 
> https://developer.mozilla.org/en-US/docs/Web/Security/Referer_header:_privacy_and_security_concerns

### 4. Strict-Transport-Security
Deze setting vertelt de browser de voorkeur voor een https verbinding, aangezien deze veiliger is.

### 5. noSniff
Deze setting past de X-Content-Type-Options aan zodat de browser niet gaat gokken welke resource er opgehaald moet worden bij onduidelijke notatie.
> https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types#mime_sniffing

### 6. Origin-Agent-Cluster
Deze setting zorgt ervoor dat de app zijn origins afschermt.
> https://www.npmjs.com/package/helmet

### 7. X-DNS-Prefetch-Control
Deze setting helpt bij hey controleren van DNS prefetching. Dit houdt in dat er meer privacy is voor de gebruiker, maar dit kost meer tijd om te laden.
> https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-DNS-Prefetch-Control

### 8. ieNoOpen
Deze setting stelt de X-Download-Options in zodat Internet Explorer 8 geen onveilige downloads kan doen.
> https://docs.microsoft.com/en-us/archive/blogs/ie/ie8-security-part-v-comprehensive-protection

### 9. Frameguard
Deze setting is ervoor om ‘Clickjacking’ tegen te gaan. Dit gebruiken attackers om te laten lijken of je ergens klikt, maar eigenlijk op iets anders klikt.
> https://en.wikipedia.org/wiki/Clickjacking

### 10. permittedCrossDomainPolicies
Deze setting schermt je domein policy af voor het laden van bepaalde content
> https://owasp.org/www-project-secure-headers/

### 11. hidePoweredBy
Deze setting verbergt welk framework is gebruikt voor de webApp. Zoals in dit geval Express. Hackers gebruiken deze info om gerichter naar zwakke plekken te zoeken
> https://helmetjs.github.io/

### 12. xssFilter
Deze setting weert script injecties op oude browsers.
> https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-XSS-Protection


***


### Toepassing CMD-JOBS
Voor CMD-JOBS heb ik de setting Content-Security-Policy aan moeten passen om op je profiel een foto te mogen uploaden en deze te laten previewen.
Om dit wel veilig te houden heb ik ingesteld dat je alleen een foto-bestand kunt uploaden in het input veld:

**BackEnd code Helmet:**
```js
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        ...helmet.contentSecurityPolicy.getDefaultDirectives(),
        "img-src": ["*", "blob:"],
      },
    },
  })
);
```

**FrontEnd code bestands validatie:**
```js
function setPreviewProfielFoto() {
    const filePath = pFoto.value;
    const allowedExtensions = /(\.jpg|\.jpeg|\.png|\.gif)$/i;
    
    if (!allowedExtensions.exec(filePath)) {
        alert('Je moet een foto bestand uploaden');
        filePath = '';
        return false;
    } 
    else 
    {
        profielFoto.src=URL.createObjectURL(event.target.files[0]);
    }
};

pFoto.addEventListener('change', setPreviewProfielFoto);
```


***


### Bronnen:
> https://www.npmjs.com/package/helmet
