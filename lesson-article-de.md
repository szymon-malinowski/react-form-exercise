###### Themen

Formular-Grundlagen in React

- Unterschied zwischen Controlled und Uncontrolled Inputs
- State-Handling für Formulardaten mit `useState`
- Formularwerte verarbeiten und absenden

Formularvalidierung

- Manuelle Validierung von Eingaben mit React
- Validierungsregeln und Fehlermeldungen umsetzen
- Ungültige Formularzustände sinnvoll behandeln

<br><br><br>
# 🧾 Formular-Grundlagen in React

Formulare gehören in React zu den wichtigsten Alltagsaufgaben. Du brauchst sie für Login-Seiten, Suchfelder, Registrierungen, Filter, Einstellungen oder Checkout-Prozesse. Gerade in React 19 gelten die klassischen Grundlagen weiterhin: Du entscheidest, ob React den Eingabewert steuert oder ob das DOM den Wert selbst verwaltet. Genau daraus entsteht der zentrale Unterschied zwischen **controlled** und **uncontrolled** Inputs. Die offiziellen React-Dokumente erklären dabei ausdrücklich, dass du Eingaben entweder kontrolliert oder unkontrolliert verwenden kannst und dass ein Input während seiner Lebensdauer nicht zwischen beiden Modi wechseln soll ([`<input>`](https://react.dev/reference/react-dom/components/input)).



<br><br><br>
## 🔁 Unterschied zwischen kontrollierten und unkontrollierten Eingaben

Ein Formularfeld in React ist im Kern erst einmal ganz normales HTML, zum Beispiel ein `<input>`, `<textarea>` oder `<select>`. Der entscheidende Punkt ist: **Wo liegt die „Wahrheit“ über den aktuellen Wert?** Liegt sie im React-State, ist das Feld kontrolliert. Liegt sie direkt im DOM, ist das Feld unkontrolliert ([`<input>`](https://react.dev/reference/react-dom/components/input), [`<select>`](https://react.dev/reference/react-dom/components/select), [`<textarea>`](https://react.dev/reference/react-dom/components/textarea)).

### Kontrollierte Eingaben

Bei einer **kontrollierten Eingabe** speichert React den aktuellen Wert im State. Das Input-Feld zeigt also immer genau das an, was im State steht. Wenn der Benutzer tippt, löst das Feld ein `onChange` aus, und du aktualisierst den State. Danach rendert React den neuen Wert wieder zurück ins Feld. React beschreibt kontrollierte Inputs genau über diese Kombination aus `value` plus `onChange` ([`<input>`](https://react.dev/reference/react-dom/components/input)).

Das klingt erst einmal nach einem Umweg, hat aber einen großen Vorteil: Du hast die volle Kontrolle. Du kannst Werte live prüfen, formatieren, sperren, zurücksetzen, filtern oder in Echtzeit mit anderen UI-Elementen synchronisieren.

```jsx
import { useState } from 'react';

export default function NameForm() {
  const [name, setName] = useState('');

  return (
    <form>
      <label>
        Name
        <input
          value={name}
          onChange={(e) => setName(e.target.value)}
        />
      </label>

      <p>Aktueller Wert im State: {name}</p>
    </form>
  );
}
```

Hier ist `name` die zentrale Datenquelle. Wenn `name` leer ist, ist auch das Eingabefeld leer. Wenn `name` `"Anna"` ist, zeigt das Eingabefeld `"Anna"` an.

### Unkontrollierte Eingaben

Bei einer **unkontrollierten Eingabe** verwaltet das DOM den Wert selbst. React liest den Wert nur dann aus, wenn du ihn brauchst, zum Beispiel beim Absenden. Dafür nutzt man oft `ref` oder `FormData`. Wenn du einen Anfangswert setzen willst, verwendest du typischerweise `defaultValue` oder `defaultChecked`, nicht `value` oder `checked` ([`<input>`](https://react.dev/reference/react-dom/components/input)).

```jsx
import { useRef } from 'react';

export default function NameForm() {
  const nameRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(nameRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Name
        <input ref={nameRef} defaultValue="" />
      </label>

      <button type="submit">Absenden</button>
    </form>
  );
}
```

Hier kennt React den aktuellen Text nicht dauerhaft im State. Das Feld lebt gewissermaßen „für sich selbst“, bis du den Wert ausliest.

### Der wichtigste praktische Unterschied

Der Unterschied ist nicht nur technisch, sondern auch konzeptionell:

| Punkt | Kontrolliert | Unkontrolliert |
|---|---|---|
| Datenquelle | React-State | DOM |
| Typische Props | `value`, `checked`, `onChange` | `defaultValue`, `defaultChecked`, `ref` |
| Geeignet für | Live-Validierung, dynamische UI, bedingte Logik | Einfache Formulare, schnelle Datenerfassung |
| Zugriff auf Werte | Immer im State vorhanden | Erst beim Auslesen |
| Aufwand | Höher | Geringer |

### Wann nimmt man was?

Wenn du Eingaben **prüfen, formatieren, anzeigen oder mit anderer Logik verknüpfen** willst, sind kontrollierte Inputs fast immer die bessere Wahl. Das ist in React die häufigste und meist klarste Lösung.

Unkontrollierte Inputs sind praktisch, wenn du ein sehr einfaches Formular hast und die Werte erst beim Senden brauchst. Auch wenn du mit klassischem HTML-Verhalten arbeiten möchtest, können sie sinnvoll sein.

### Wichtige Regel: nicht mitten im Lebenszyklus wechseln

React weist ausdrücklich darauf hin, dass ein Input **nicht gleichzeitig kontrolliert und unkontrolliert** sein darf und **nicht zwischen beiden Zuständen wechseln** soll ([`<input>`](https://react.dev/reference/react-dom/components/input)). Ein typischer Fehler ist zum Beispiel:

```jsx
<input value={name} />
```

wenn `name` am Anfang `undefined` ist und später ein String wird. Dann war das Feld erst unkontrolliert und wird später kontrolliert. Das kann Warnungen und schwer erkennbare Bugs verursachen.

Sauber ist stattdessen:

```jsx
const [name, setName] = useState('');
```

Dann ist von Anfang an klar: Dieses Feld ist kontrolliert.

### Besonderheit bei Checkboxen und Radios

Bei Textfeldern arbeitest du mit `value`, aber bei Checkboxen und Radios ist nicht der Text entscheidend, sondern ob sie **aktiviert** sind. Deshalb verwendet man dort `checked` und `onChange` ([`<input>`](https://react.dev/reference/react-dom/components/input)).

```jsx
const [accepted, setAccepted] = useState(false);

<input
  type="checkbox"
  checked={accepted}
  onChange={(e) => setAccepted(e.target.checked)}
/>
```

### Visualisierung: Datenfluss bei kontrollierten und unkontrollierten Eingaben

```mermaid
flowchart LR
    A[Benutzer tippt] --> B[onChange]
    B --> C[React State wird aktualisiert]
    C --> D[value/checked wird neu ins Feld gerendert]

    E[Benutzer tippt] --> F[DOM speichert den Wert direkt]
    F --> G[Wert wird erst später ausgelesen]
```

Obere Kette: kontrolliert. Untere Kette: unkontrolliert.



<br><br><br>
## 🗂️ State-Handling für Formulardaten mit `useState`

In React ist `useState` der Standardweg, um lokale Eingabedaten zu speichern. Der Hook liefert dir einen Wert und eine Funktion zum Aktualisieren. React erklärt `useState` als Mechanismus, um einer Komponente State hinzuzufügen ([`useState`](https://react.dev/reference/react/useState)).

### Ein einzelnes Eingabefeld verwalten

Für ein einziges Feld ist das sehr direkt:

```jsx
import { useState } from 'react';

export default function EmailField() {
  const [email, setEmail] = useState('');

  return (
    <input
      type="email"
      value={email}
      onChange={(e) => setEmail(e.target.value)}
    />
  );
}
```

Hier passiert gedanklich immer dieselbe Schleife:

1. Benutzer tippt.
2. `onChange` wird ausgelöst.
3. `setEmail(...)` speichert den neuen Wert.
4. React rendert neu.
5. Das Feld zeigt den neuen State an.

React weist außerdem darauf hin, dass `onChange` bei React-Inputs auf jede Eingabe sofort reagiert, also praktisch bei jedem Tastendruck ([`<input>`](https://react.dev/reference/react-dom/components/input)). Das ist ideal für Live-Validierung oder Live-Anzeige.

### Mehrere Felder in einem Objekt speichern

Sobald ein Formular mehrere Felder hat, ist es meist übersichtlicher, die Werte in einem Objekt zu speichern:

```jsx
import { useState } from 'react';

export default function RegisterForm() {
  const [formData, setFormData] = useState({
    firstName: '',
    email: '',
    password: '',
    acceptedTerms: false,
    role: 'user',
  });

  function handleChange(e) {
    const { name, type, value, checked } = e.target;

    setFormData((prev) => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value,
    }));
  }

  return (
    <form>
      <input
        name="firstName"
        value={formData.firstName}
        onChange={handleChange}
        placeholder="Vorname"
      />

      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="E-Mail"
      />

      <input
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
        placeholder="Passwort"
      />

      <label>
        <input
          name="acceptedTerms"
          type="checkbox"
          checked={formData.acceptedTerms}
          onChange={handleChange}
        />
        AGB akzeptieren
      </label>

      <select
        name="role"
        value={formData.role}
        onChange={handleChange}
      >
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </select>
    </form>
  );
}
```

Diese Technik ist sehr verbreitet, weil du damit für viele Felder **nur einen einzigen Change-Handler** brauchst. Das funktioniert, weil jedes Feld ein `name`-Attribut hat und du mit `[name]` genau das passende Feld im State aktualisieren kannst.

### Warum die funktionale Form von `setState` sinnvoll ist

In diesem Beispiel wurde `setFormData((prev) => ...)` verwendet. Das ist die funktionale Form des State-Updates. Sie ist besonders nützlich, wenn du den neuen Zustand aus dem vorherigen ableitest. React empfiehlt diese Form genau für solche Fälle ([`useState`](https://react.dev/reference/react/useState)).

Der Vorteil ist, dass du nicht mit einem möglicherweise veralteten Wert arbeitest, sondern garantiert den letzten bekannten State bekommst.

### `value` für Textfelder, `checked` für Checkboxen

Ein sehr häufiger Anfängerfehler ist, alles mit `value` zu behandeln. Das funktioniert bei Checkboxen nicht sauber, weil dort der eigentliche Zustand „an/aus“ über `checked` läuft ([`<input>`](https://react.dev/reference/react-dom/components/input)).

Darum ist dieser Teil wichtig:

```jsx
[type === 'checkbox' ? checked : value]
```

Genauer gesagt wird in der Praxis meist so geschrieben:

```jsx
[name]: type === 'checkbox' ? checked : value
```

Damit behandelst du beide Fälle korrekt.

### Textarea und Select funktionieren nach demselben Prinzip

Auch `<textarea>` und `<select>` werden in React kontrolliert, indem du `value` mit `onChange` kombinierst. React dokumentiert beide Komponenten ausdrücklich auf dieselbe Art ([`<textarea>`](https://react.dev/reference/react-dom/components/textarea), [`<select>`](https://react.dev/reference/react-dom/components/select)).

```jsx
const [message, setMessage] = useState('');
const [country, setCountry] = useState('de');

<textarea
  value={message}
  onChange={(e) => setMessage(e.target.value)}
/>

<select
  value={country}
  onChange={(e) => setCountry(e.target.value)}
>
  <option value="de">Deutschland</option>
  <option value="at">Österreich</option>
  <option value="ch">Schweiz</option>
</select>
```

### Ein gutes mentales Modell

Du kannst dir kontrollierte Formulare in React so merken:

- Das Eingabefeld ist nur die Oberfläche.
- Der eigentliche Wert lebt im State.
- Jede Änderung geht erst durch deine React-Logik.
- Erst dann erscheint der neue Wert wieder im Feld.

Genau deshalb sind kontrollierte Formulare so mächtig: Du hast jederzeit volle Einsicht und Kontrolle.



<br><br><br>
## 📤 Formularwerte verarbeiten und absenden

Das Absenden eines Formulars wirkt in React einfach, aber hier passieren mehrere wichtige Dinge gleichzeitig. In klassischem HTML würde ein Formular beim Absenden typischerweise die Seite neu laden oder zu einer Ziel-URL senden. In React fängt man das meist mit `onSubmit` ab und verhindert das Standardverhalten mit `event.preventDefault()`, damit man die Daten selbst verarbeiten kann. React dokumentiert `onSubmit` am `<form>`-Element und die Möglichkeit, Formulare kontrolliert zu behandeln ([`<form>`](https://react.dev/reference/react-dom/components/form)).

### Absenden mit kontrollierten Formularen

Wenn du kontrollierte Inputs verwendest, liegen alle Werte bereits im State. Das ist sehr angenehm, weil du beim Absenden nichts mehr „einsammeln“ musst.

```jsx
import { useState } from 'react';

export default function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: '',
  });

  function handleChange(e) {
    const { name, value } = e.target;

    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  }

  function handleSubmit(e) {
    e.preventDefault();

    console.log('Formulardaten:', formData);

    // Hier könntest du z. B. eine API aufrufen:
    // await fetch('/api/contact', {
    //   method: 'POST',
    //   headers: { 'Content-Type': 'application/json' },
    //   body: JSON.stringify(formData),
    // });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={formData.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="E-Mail"
      />

      <textarea
        name="message"
        value={formData.message}
        onChange={handleChange}
        placeholder="Nachricht"
      />

      <button type="submit">Senden</button>
    </form>
  );
}
```

Hier ist der Vorteil ganz klar: `handleSubmit` bekommt die Daten direkt aus `formData`. Du musst nicht erst im DOM nachsehen.

### Absenden mit unkontrollierten Formularen über `FormData`

Wenn du unkontrollierte Felder verwendest oder klassischer mit dem Formular arbeiten willst, ist `FormData` sehr praktisch. Die Web-API sammelt die Daten eines Formulars anhand der Felder im DOM ([`FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData)).

```jsx
export default function SimpleForm() {
  function handleSubmit(e) {
    e.preventDefault();

    const formData = new FormData(e.currentTarget);
    const values = Object.fromEntries(formData.entries());

    console.log(values);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" defaultValue="" />
      <input name="email" type="email" defaultValue="" />
      <button type="submit">Absenden</button>
    </form>
  );
}
```

`FormData` ist besonders nützlich, wenn du nicht für jedes einzelne Feld State pflegen möchtest. Es ist eine gute Brücke zwischen React und klassischem Formularverhalten.

### Was beim Absenden typischerweise passiert

In echten Anwendungen folgt das Absenden fast immer diesem Ablauf:

```mermaid
flowchart TD
    A[Benutzer klickt auf Absenden] --> B[onSubmit wird ausgelöst]
    B --> C[preventDefault stoppt Standard-Reload]
    C --> D[Werte werden gelesen]
    D --> E[Validierung]
    E --> F{Gültig?}
    F -- Nein --> G[Fehlermeldungen anzeigen]
    F -- Ja --> H[Daten senden]
    H --> I[Erfolg oder Serverfehler behandeln]
```

Das zeigt etwas Wichtiges: **Absenden ist nie nur „Button klicken“**, sondern fast immer ein kleiner Prozess aus Datenerfassung, Prüfung und anschließender Verarbeitung.

### Daten aufbereiten vor dem Senden

Oft schickt man Formularwerte nicht 1:1 weiter, sondern bereitet sie vorher auf. Zum Beispiel:

- Leerzeichen am Anfang und Ende entfernen
- Zahlen umwandeln
- Checkboxen in echte Booleans überführen
- optionale Felder auf `null` setzen
- Felder zusammenführen oder umbenennen

```jsx
function handleSubmit(e) {
  e.preventDefault();

  const payload = {
    name: formData.name.trim(),
    email: formData.email.trim().toLowerCase(),
    message: formData.message.trim(),
  };

  console.log(payload);
}
```

Das ist ein sehr sinnvoller Schritt, weil deine Daten dadurch konsistenter werden.

### Formular nach Erfolg zurücksetzen

Nach erfolgreichem Absenden kann es sinnvoll sein, das Formular zu leeren. Bei kontrollierten Formularen machst du das, indem du den State zurücksetzt:

```jsx
setFormData({
  name: '',
  email: '',
  message: '',
});
```

Bei unkontrollierten Formularen kannst du stattdessen das Formular selbst zurücksetzen, zum Beispiel mit `e.currentTarget.reset()` oder über die DOM-Methoden. In React ist bei kontrollierten Formularen aber der State die maßgebliche Stelle.

### React 19: Formulare können zusätzlich mit `action` arbeiten

In React 19 gibt es rund um Formulare neue Möglichkeiten, etwa formularbasierte Actions am `<form>` und Status-Hooks wie `useFormStatus`. Die Grundlagen von Eingaben, `useState`, `onChange` und manueller Validierung bleiben aber unverändert wichtig ([`<form>`](https://react.dev/reference/react-dom/components/form), [`useFormStatus`](https://react.dev/reference/react-dom/hooks/useFormStatus)). Gerade wenn du Formulare lokal prüfen oder kontrollierte Eingaben bauen möchtest, arbeitest du weiterhin sehr oft mit den hier gezeigten Mustern.



<br><br><br>
# ✅ Formularvalidierung



<br><br><br>
## 🛠️ Manuelle Validierung von Eingaben mit React

Validierung bedeutet: Du prüfst, ob die eingegebenen Daten fachlich korrekt und vollständig sind. React validiert Eingaben nicht automatisch für dich. Du kannst zwar eingebaute HTML-Regeln wie `required`, `type="email"` oder `minLength` nutzen, aber bei **manueller Validierung in React** definierst du selbst, welche Regeln gelten und wann Fehlermeldungen erscheinen. Die Browser bieten dafür native Validierungsmechanismen, React lässt dir aber bewusst die Freiheit, eigene Logik umzusetzen ([Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)).

### Was man überhaupt validiert

Typische Prüfungen sind:

- Pflichtfelder dürfen nicht leer sein
- E-Mail muss ein plausibles Format haben
- Passwort braucht eine Mindestlänge
- zwei Felder müssen zusammenpassen, etwa Passwort und Passwort-Wiederholung
- Zahlen müssen in einem erlaubten Bereich liegen
- Checkboxen müssen bestätigt sein
- bestimmte Zeichen oder Eingabelängen sind nicht erlaubt

### Der Kern: eine Validierungsfunktion

Der sauberste Weg ist fast immer, eine eigene Funktion zu schreiben, die alle Regeln prüft und ein Fehlerobjekt zurückgibt.

```jsx
function validate(values) {
  const errors = {};

  if (!values.name.trim()) {
    errors.name = 'Bitte gib deinen Namen ein.';
  }

  if (!values.email.trim()) {
    errors.email = 'Bitte gib deine E-Mail-Adresse ein.';
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = 'Bitte gib eine gültige E-Mail-Adresse ein.';
  }

  if (!values.password) {
    errors.password = 'Bitte gib ein Passwort ein.';
  } else if (values.password.length < 8) {
    errors.password = 'Das Passwort muss mindestens 8 Zeichen lang sein.';
  }

  return errors;
}
```

Die Idee dahinter ist sehr wichtig:  
Du trennst **Eingabedaten** von **Fehlerdaten**.

- `formData` enthält, was der Benutzer geschrieben hat.
- `errors` enthält, was daran problematisch ist.

### Vollständiges Beispiel mit manueller Validierung

```jsx
import { useState } from 'react';

export default function RegisterForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    password: '',
  });

  const [errors, setErrors] = useState({});

  function validate(values) {
    const nextErrors = {};

    if (!values.name.trim()) {
      nextErrors.name = 'Bitte gib deinen Namen ein.';
    }

    if (!values.email.trim()) {
      nextErrors.email = 'Bitte gib deine E-Mail-Adresse ein.';
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
      nextErrors.email = 'Bitte gib eine gültige E-Mail-Adresse ein.';
    }

    if (!values.password) {
      nextErrors.password = 'Bitte gib ein Passwort ein.';
    } else if (values.password.length < 8) {
      nextErrors.password = 'Das Passwort muss mindestens 8 Zeichen lang sein.';
    }

    return nextErrors;
  }

  function handleChange(e) {
    const { name, value } = e.target;

    setFormData((prev) => {
      const nextValues = { ...prev, [name]: value };
      setErrors(validate(nextValues));
      return nextValues;
    });
  }

  function handleSubmit(e) {
    e.preventDefault();

    const nextErrors = validate(formData);
    setErrors(nextErrors);

    if (Object.keys(nextErrors).length > 0) {
      return;
    }

    console.log('Formular ist gültig:', formData);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="name">Name</label>
        <input
          id="name"
          name="name"
          value={formData.name}
          onChange={handleChange}
          aria-invalid={errors.name ? 'true' : 'false'}
          aria-describedby={errors.name ? 'name-error' : undefined}
        />
        {errors.name && <p id="name-error">{errors.name}</p>}
      </div>

      <div>
        <label htmlFor="email">E-Mail</label>
        <input
          id="email"
          name="email"
          type="email"
          value={formData.email}
          onChange={handleChange}
          aria-invalid={errors.email ? 'true' : 'false'}
          aria-describedby={errors.email ? 'email-error' : undefined}
        />
        {errors.email && <p id="email-error">{errors.email}</p>}
      </div>

      <div>
        <label htmlFor="password">Passwort</label>
        <input
          id="password"
          name="password"
          type="password"
          value={formData.password}
          onChange={handleChange}
          aria-invalid={errors.password ? 'true' : 'false'}
          aria-describedby={errors.password ? 'password-error' : undefined}
        />
        {errors.password && <p id="password-error">{errors.password}</p>}
      </div>

      <button type="submit">Registrieren</button>
    </form>
  );
}
```

Hier sieht man mehrere gute Muster gleichzeitig:

- Die Werte liegen in `formData`
- Die Fehler liegen in `errors`
- Beim Ändern wird neu geprüft
- Beim Absenden wird noch einmal vollständig geprüft
- `noValidate` verhindert die nativen Browser-Meldungen, wenn du deine eigene Validierungs-UI verwenden willst ([Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation))

### Wann validiert man?

Das ist eine wichtige Design-Frage. Es gibt drei typische Zeitpunkte:

| Zeitpunkt | Bedeutung | Typischer Einsatz |
|---|---|---|
| Beim Tippen (`onChange`) | Sofortige Rückmeldung | gut für einfache Regeln |
| Beim Verlassen des Feldes (`onBlur`) | Fehler erst zeigen, wenn das Feld wirklich bearbeitet wurde | oft angenehmer für Nutzer |
| Beim Absenden (`onSubmit`) | vollständige Prüfung vor dem Senden | immer nötig |

Wenn du auf `onChange` validierst, bekommt der Nutzer sehr schnelle Rückmeldung. Das ist gut, kann aber nerven, wenn Fehlermeldungen zu früh erscheinen. Darum wird oft zusätzlich mit einem **touched-Zustand** gearbeitet.

### Fehler nicht zu früh zeigen: `touched`

Ein Benutzer soll nicht schon beim ersten Rendern sehen: „Name fehlt“, „E-Mail fehlt“, „Passwort fehlt“. Das wirkt unfreundlich. Deshalb speichert man oft, welche Felder schon „berührt“ wurden, also mindestens einmal Fokus hatten oder verändert wurden.

```jsx
const [touched, setTouched] = useState({
  name: false,
  email: false,
  password: false,
});

function handleBlur(e) {
  const { name } = e.target;
  setTouched((prev) => ({ ...prev, [name]: true }));
}
```

Dann zeigst du Fehlermeldungen nur, wenn ein Feld bereits berührt wurde oder wenn das Formular abgesendet wurde. Das verbessert die Nutzererfahrung deutlich.

### Fachlich wichtig: Client-Validierung ersetzt keine Server-Validierung

Auch wenn dein React-Formular perfekt validiert, dürfen sicherheitsrelevante Prüfungen niemals nur im Browser stattfinden. Benutzer können JavaScript manipulieren, Requests manuell absenden oder Validierung umgehen. Deshalb muss der Server alle wichtigen Regeln ebenfalls prüfen. Die clientseitige Validierung dient hauptsächlich der Benutzerfreundlichkeit und schnellen Rückmeldung.



<br><br><br>
## 📏 Validierungsregeln und Fehlermeldungen umsetzen

Validierung besteht nicht nur aus „wahr oder falsch“. Gute Formulare brauchen **klare Regeln** und **verständliche Fehlermeldungen**. Beides zusammen entscheidet darüber, ob ein Formular angenehm oder frustrierend ist.

### Gute Validierungsregeln formulieren

Eine Regel sollte immer fachlich klar sein. Beispiele:

- „Dieses Feld ist erforderlich.“
- „Die E-Mail-Adresse muss gültig aussehen.“
- „Das Passwort braucht mindestens 8 Zeichen.“
- „Das Geburtsdatum darf nicht in der Zukunft liegen.“
- „Die Bestätigung muss mit dem Passwort übereinstimmen.“

Diese Regeln solltest du möglichst nah an der Domäne formulieren. Ein Registrierungsformular hat andere Regeln als ein Suchformular. Nicht jedes Feld muss maximal streng validiert werden.

### Feldbezogene Fehler sind besser als allgemeine Fehler

Wenn möglich, sollte jede Fehlermeldung direkt am betroffenen Feld erscheinen. Dadurch versteht der Benutzer sofort:

- **wo** das Problem liegt
- **was** falsch ist
- **wie** er es beheben kann

Statt nur oben zu schreiben „Formular ungültig“, ist besser:

- unter dem Namensfeld: „Bitte gib deinen Namen ein.“
- unter dem E-Mail-Feld: „Bitte gib eine gültige E-Mail-Adresse ein.“

Allgemeine Fehler sind trotzdem sinnvoll, wenn das Problem nicht einem einzelnen Feld gehört, etwa: „Speichern war gerade nicht möglich.“

### Fehlermeldungen sollen konkret und hilfreich sein

Schlechte Fehlermeldung:

> Ungültige Eingabe

Bessere Fehlermeldung:

> Die E-Mail-Adresse muss ein `@` und eine Domain enthalten.

Noch besser ist oft eine Mischung aus Klarheit und Kürze:

> Bitte gib eine gültige E-Mail-Adresse ein.

Die Meldung soll verständlich sein, aber nicht belehrend oder technisch.

### Beispiel: Regeln und Meldungen gemeinsam definieren

```jsx
function validate(values) {
  const errors = {};

  if (!values.username.trim()) {
    errors.username = 'Bitte gib einen Benutzernamen ein.';
  } else if (values.username.trim().length < 3) {
    errors.username = 'Der Benutzername muss mindestens 3 Zeichen lang sein.';
  }

  if (!values.email.trim()) {
    errors.email = 'Bitte gib deine E-Mail-Adresse ein.';
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = 'Bitte gib eine gültige E-Mail-Adresse ein.';
  }

  if (!values.password) {
    errors.password = 'Bitte gib ein Passwort ein.';
  } else if (values.password.length < 8) {
    errors.password = 'Das Passwort muss mindestens 8 Zeichen lang sein.';
  }

  if (values.password !== values.confirmPassword) {
    errors.confirmPassword = 'Die Passwörter stimmen nicht überein.';
  }

  return errors;
}
```

Hier sieht man gut, wie jede Regel direkt eine passende Nachricht bekommt.

### Sinnvolle Kombination aus HTML-Regeln und React-Logik

Auch wenn du manuell validierst, kannst du HTML-Eigenschaften zusätzlich verwenden. Attribute wie `required`, `minLength`, `maxLength`, `pattern` oder `type="email"` sind Teil der nativen HTML-Validierung ([Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)). In React kannst du sie als zusätzliche semantische Information setzen, selbst wenn du die eigentliche Fehleranzeige selbst übernimmst.

```jsx
<input
  name="email"
  type="email"
  required
  value={formData.email}
  onChange={handleChange}
/>
```

Das hat zwei Vorteile:

Erstens beschreibt das Feld dadurch bereits auf HTML-Ebene, was erwartet wird. Zweitens kann es bei Barrierefreiheit, Browser-Verhalten und allgemeiner Semantik helfen. Wenn du aber komplett eigene Fehlermeldungen zeigen willst, arbeitest du häufig mit `noValidate`, damit die Browser-Popups nicht parallel erscheinen.

### Fehlermeldungen bedingt rendern

In React zeigst du Meldungen normalerweise nur dann an, wenn es wirklich einen Fehler gibt:

```jsx
{errors.email && <p id="email-error">{errors.email}</p>}
```

Das ist schlicht, klar und gut lesbar. So bleibt die Oberfläche sauber, bis sie wirklich Rückmeldung geben muss.

### Visuelles und semantisches Fehler-Markup

Ein Fehler sollte nicht nur optisch sichtbar sein, sondern auch semantisch erkennbar sein. Genau dafür gibt es Attribute wie `aria-invalid` und `aria-describedby`, die Hilfstechnologien bei der Zuordnung von Eingabefeld und Fehlermeldung unterstützen ([`aria-invalid`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-invalid), [`aria-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby)).

```jsx
<input
  id="email"
  name="email"
  value={formData.email}
  onChange={handleChange}
  aria-invalid={errors.email ? 'true' : 'false'}
  aria-describedby={errors.email ? 'email-error' : undefined}
/>

{errors.email && <p id="email-error">{errors.email}</p>}
```

Das ist besonders wichtig, weil gute Formulare nicht nur „funktionieren“, sondern auch verständlich und zugänglich sein sollen.

### Regeln zentral halten statt überall verteilen

Eine sehr gute Praxis ist, Validierungslogik nicht quer durch JSX, `onChange`, `onSubmit` und CSS zu verstreuen. Besser ist:

- eine zentrale `validate`-Funktion
- ein einheitliches `errors`-Objekt
- klare Anzeige direkt am Feld

Dadurch wird dein Code leichter wartbar, testbar und erweiterbar.



<br><br><br>
## 🚫 Ungültige Formularzustände sinnvoll behandeln

Ein Formular ist nicht einfach nur „gültig“ oder „ungültig“. In der Praxis gibt es viele Zwischenzustände:

- noch leer
- teilweise ausgefüllt
- einzelne Felder fehlerhaft
- gerade am Prüfen
- gerade am Senden
- vom Server abgelehnt
- erfolgreich abgesendet

Diese Zustände sauber zu behandeln, ist der Unterschied zwischen einem rohen Formular und einer wirklich guten Benutzeroberfläche.

### Ungültig heißt nicht: alles blockieren und nichts erklären

Ein häufiger Fehler ist, den Senden-Button einfach zu deaktivieren, ohne sichtbar zu machen, warum das Formular nicht abgesendet werden kann. Das ist für Nutzer oft frustrierend. Wenn du einen Button deaktivierst, sollte trotzdem klar erkennbar sein:

- welche Felder problematisch sind
- welche Regeln verletzt wurden
- was als Nächstes zu tun ist

Ein deaktivierter Button kann sinnvoll sein, aber nicht als einzige Rückmeldung.

### Fehler am Feld zeigen, nicht nur global

Wenn ein Formular ungültig ist, sollte die Rückmeldung möglichst nah an der Ursache liegen. Ein roter Rahmen allein reicht oft nicht. Die Kombination aus

- visuellem Hinweis
- klarer Fehlermeldung
- semantischer Kennzeichnung

ist deutlich besser.

```jsx
<input
  name="password"
  type="password"
  value={formData.password}
  onChange={handleChange}
  aria-invalid={errors.password ? 'true' : 'false'}
/>

{errors.password && <p>{errors.password}</p>}
```

### Nicht alle Fehler sofort beim ersten Rendern zeigen

Ein leeres Formular direkt mit mehreren roten Fehlermeldungen zu starten, wirkt hart und unfreundlich. Darum ist es oft besser:

- Feldfehler erst nach `onBlur` zu zeigen
- oder nach dem ersten Absendeversuch
- oder bei kritischen Regeln während des Tippens, aber mit Augenmaß

Diese Staffelung ist wichtig, weil Formulare sonst „gegen den Benutzer arbeiten“ statt ihn zu unterstützen.

### Eingaben bei Fehlern nicht löschen

Wenn ein Formular ungültig ist, solltest du die bereits eingegebenen Werte in der Regel **nicht** zurücksetzen. Sonst muss der Benutzer alles erneut eingeben. Das ist einer der frustrierendsten Formularfehler überhaupt.

Gute Behandlung heißt:

- Werte bleiben erhalten
- nur Fehler werden angezeigt
- Benutzer kann gezielt korrigieren

Gerade kontrollierte Formulare machen das sehr einfach, weil der State ohnehin die aktuelle Eingabe enthält.

### Absenden nur abbrechen, nicht das UI zerstören

Beim Submit sollte dein Code typischerweise so aufgebaut sein:

```jsx
function handleSubmit(e) {
  e.preventDefault();

  const nextErrors = validate(formData);
  setErrors(nextErrors);

  if (Object.keys(nextErrors).length > 0) {
    return;
  }

  // erst hier absenden
}
```

Das bedeutet: Wenn das Formular ungültig ist, wird das Senden abgebrochen, aber die Oberfläche bleibt stabil. Alle Werte bleiben sichtbar. Genau so sollte es sein.

### Serverseitige Fehler zusätzlich berücksichtigen

Es gibt Fehler, die du clientseitig gar nicht sicher wissen kannst, zum Beispiel:

- „Diese E-Mail ist bereits registriert“
- „Benutzername ist schon vergeben“
- „Token ist abgelaufen“
- „Speichern auf dem Server fehlgeschlagen“

Darum solltest du neben `errors` für Feldfehler oft noch einen allgemeinen Fehlerzustand haben:

```jsx
const [serverError, setServerError] = useState('');
```

Dann kannst du etwa oberhalb des Formulars eine allgemeine Meldung ausgeben, wenn der Server das Absenden ablehnt.

### Pending-Zustände sauber behandeln

Ein Formular ist auch dann in einem besonderen Zustand, wenn es gerade abgesendet wird. In React 19 gibt es dafür rund um Form-Status neue Möglichkeiten, etwa `useFormStatus` bei formularbasierten Actions ([`useFormStatus`](https://react.dev/reference/react-dom/hooks/useFormStatus)). Unabhängig davon gilt fachlich immer dasselbe:

- Zeige an, dass gerade gesendet wird
- verhindere versehentliche Mehrfach-Submits
- lass den Benutzer verstehen, was gerade passiert

Typische UI-Maßnahmen:

- Submit-Button temporär deaktivieren
- Beschriftung ändern, z. B. „Wird gesendet…“
- Spinner oder Statushinweis anzeigen

### Fokus sinnvoll setzen

Wenn ein Formular ungültig abgesendet wurde, ist es sehr hilfreich, den Fokus zum ersten fehlerhaften Feld zu bewegen oder zumindest deutlich sichtbar zu machen, wo die Probleme liegen. Das verbessert die Bedienbarkeit erheblich, besonders bei längeren Formularen und für Tastaturnutzung.

### Ein robustes mentales Modell für ungültige Zustände

Ein gutes React-Formular trennt vier Dinge sauber voneinander:

| Bereich | Zweck |
|---|---|
| `formData` | aktuelle Werte |
| `errors` | feldbezogene Validierungsprobleme |
| `touched` oder `submitted` | wann Fehler sichtbar werden sollen |
| `isSubmitting` oder Formularstatus | ob gerade gesendet wird |

Wenn du diese Zustände sauber trennst, werden Formulare deutlich verständlicher. Dann weiß dein Code immer:

- **Was hat der Benutzer eingegeben?**
- **Was daran ist falsch?**
- **Soll der Fehler schon sichtbar sein?**
- **Wird gerade gesendet oder nicht?**

Genau diese Trennung macht Formulare in React stabil, nachvollziehbar und gut wartbar.