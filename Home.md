## Herhaalde styling
De standaard styling voor de body is:
Hier maak ik de achtergrond zwart en verplaats ik de grid naar het midden door middel van de een flexbox
```
body {
  background-color: black;
  display: flex;
  justify-content: center;
}
```
Ik heb om de content in de body een div gezet, zodat ik de achtergrond zwart kon maken en de achtergrond van de div wit.
```
body > div {
  background-color: white;
}
```
Elke layout heeft een standaard styling. De grid heeft een het formaat van een A4 en heeft wit ruimte om de grid en tussen de grid items. Ik zorg ervoor dat de tekst niet kan overflowen of het formaat van de grid kan beïnvloeden.
```
body > div {
  height: 297mm;
  width: 210mm;
  padding: .5rem;
  display: grid;
  gap: .5rem;
}
body > div * {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: clip;
}
header {
  grid-area: header;
}
nav {
  grid-area: nav;
}
main {
  grid-area: main;
}
footer {
  grid-area: footer;
}
```
## Layout 1
```
grid-template-columns: .25fr 1fr;
grid-template-rows:  .25fr 1fr .2fr;
grid-template-areas:
  'header header'
  'nav main'
  'footer footer';
```
![IMG-2374](https://user-images.githubusercontent.com/47314813/197392390-22d7b882-8258-4db1-8c51-942a928f2895.jpg)
## Layout 2
```
grid-template-columns: 1fr;
grid-template-rows: .25fr .2fr 1fr .2fr;
grid-template-areas:
  'header'
  'nav'
  'main'
  'footer';
```
![IMG-2382](https://user-images.githubusercontent.com/47314813/197392393-18465e25-6654-420b-93c4-9d70d4c9ec7e.jpg)
## Layout 3
```
grid-template-columns: 1fr 1fr;
grid-template-rows: 1fr .2fr .2fr;
grid-template-areas:
  'main main'
  'footer footer'
  'header nav';
```
![IMG-2381](https://user-images.githubusercontent.com/47314813/197392394-4f500508-c261-451f-bfea-572366add582.jpg)
## Layout 4
```
grid-template-columns: 1fr .25fr;
grid-template-rows:  1fr 1fr;
grid-template-areas:
  'main header'
  'footer nav';
```
![IMG-2379](https://user-images.githubusercontent.com/47314813/197392398-f25cb1be-bf39-42f0-803e-8d0fac907640.jpg)
## Layout 5
```
grid-template-columns: 1fr 1fr;
grid-template-rows: .25fr 1fr .2fr;
grid-template-areas:
  'header header'
  'main nav'
  'main footer';
```
![IMG-2380](https://user-images.githubusercontent.com/47314813/197392400-257bea58-0744-4f0d-aac0-abc63675cf21.jpg)
## Layout 6
```
grid-template-columns: .25fr 1fr .3fr;
grid-template-rows: .25fr 1fr;
grid-template-areas:
  'header header footer'
  'nav main footer';
```
![IMG-2378](https://user-images.githubusercontent.com/47314813/197392401-94d88262-b7b6-47f3-a98d-508e9bd02e83.jpg)
## Layout 7
```
grid-template-columns: .3fr 1fr;
grid-template-rows: .25fr 1fr .2fr;
grid-template-areas:
  'nav header'
  'nav main'
  'nav footer';
```
![IMG-2376](https://user-images.githubusercontent.com/47314813/197392403-1afb6bc6-25b8-4f80-8b7d-5baea2597997.jpg)
## Layout 8
```
grid-template-columns: 1fr 1fr 1fr;
grid-template-rows: .3fr 1fr;
grid-template-areas:
  'header header header'
  'nav main footer';
```
![IMG-2377](https://user-images.githubusercontent.com/47314813/197392404-3c916194-008a-4b5e-aa4e-8d05429442e5.jpg)
## Layout 9
```
grid-template-columns: .3fr 1fr;
grid-template-rows: .3fr 1fr .3fr;
grid-template-areas:
  'header nav'
  'main main'
  'footer footer';
```
![IMG-2375](https://user-images.githubusercontent.com/47314813/197392406-f21c3af4-fb09-4117-926a-54a94cf40839.jpg)
