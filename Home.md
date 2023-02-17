Vasilis vertelde mij in de uitleg interaction over deze punten:
**:active**
Als je erop klikt of tap + klik

**:focus**
Interactive elementen
je kan de actie uitvoeren waar het element voor gemaakt is
maak het niet te subtiel; maak overdreven / over de top

**:focus-visible**
Alleen zichtbaar als je de tap toets gebruikt

**:focus-within**
Zodra de child een focus heeft, wordt de parent gefocused

**:hover**
Niet gebruiken als er content te tonen of een menu uit te klappen

Vervolgens wist ik niet precies waar ik moest beginnen met mijn vuurwerk project, dus heb ik gevraagd aan Vasilis hoe ik het best verder kan werken. Hij vertelde mij om te straten met box-shadows, animaties en chainen.

Omdat box shadows veel lijkt op drop shadows was ik perongeluk verder gegaan met drop shadows. Daar heb ik gespeeld met verschillende soorten kleuren in een linear-gradient(die ik nog nooit heb gebruikt).

`body{`
    `padding: 0;`
    `margin: 0;`
    `background: #000;`
`}`
`.shadow{`
    `position: relative;`
    `margin: 200px auto 0;`
    `width: 400px;`
    `height: 250px;`
    `background: linear-gradient(0deg,#000,#262626); /* voor het eerst gebruikt*/`
`}`

`.shadow::before{`
    `content: '';`
    `position: absolute;`
    `top: -2px;`
    `left: -2px;`
    `/* background: `
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(217deg, rgba(255,0,0,.8), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, rgba(0,255,0,.8), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(336deg, rgba(0,0,255,.8), rgba(0,0,255,0) 70.71%),    `
                `linear-gradient(217deg, hsl(325, 100%, 49%), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(217deg, rgba(255,0,0,.8), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(336deg, rgba(0,0,255,.8), rgba(0,0,255,0) 70.71%),    `
                `linear-gradient(217deg, hsl(325, 100%, 49%), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%); */`
    `/* background: linear-gradient(45deg,hsl(325, 100%, 49%),hsl(240, 100%, 50%),hsl(120, 100%, 50%),hsl(60, 100%, 50%),hsl(0, 100%, 50%)); */`
    `background: linear-gradient(45deg,#fb0094,#0000ff,#00ff00,#ffff00,#ff0000,#fb0094,#0000ff,#00ff00,#ffff00,#ff0000);`
    `background-size: 400%;`
    `width: calc(100% + 4px);`
    `height: calc(100% + 4px);`
    `z-index: -1;`
    `animation: animate 20s linear infinite;`
`}`
`@keyframes animate {`
    `0% {`
        `background-position: 0 0;`
    `}`
    `40% {`
        `background-position: 300% 0;`
    `}`
    `0% {`
        `background-position: 0 0;`
    `}`
`}``







**:checked**
The :checked pseudo-class in CSS selects elements when they are in the selected state. It is only associated with input ( <input> ) elements of type radio and checkbox . The :checked pseudo-class selector matches radio and checkbox input types when checked or toggled to an on state.

**:indeterminate**
The :indeterminate CSS pseudo-class represents any form element whose state is indeterminate, such as checkboxes which have their HTML indeterminate attribute set to true , radio buttons which are members of a group in which all radio buttons are unchecked, and indeterminate <progress> elements

**:target**
The target selector is used to represent a unique element (the target element) with an id matching the URL's fragment. It can be used to style the current active target element. URLs with a # followed by an anchor name link to a certain element within a document. The element being linked to is the target element.

**scroll-behaviour**
Kan je aanpassen

**je kan op de html, body en head een id geven**

**kan met pijltjes in de focus state gaan**

Resultaat(ik ben van plan om dit ook te gebruiken in mijn vuurwerkshow)
![image](https://user-images.githubusercontent.com/90199203/219308029-e2cc8289-3c26-4673-86b6-dd76520ca1d5.png)

16/2
to-do-list
Deep work
- drop shadow
- animation
- chainen

filter: drop-shadow(2px 3px 10px grey)
dan gaat de dropshadow om de png heen en niet de box

je kan position absolute gebruiken om je vuurwerk overal op het scherm te plaatsen.

videos bekeken:
https://www.youtube.com/watch?v=jEuvbVVkcT0
https://www.youtube.com/watch?v=TZRSXNc0T1k
https://www.youtube.com/watch?v=Yon4l3MUBGY

Vraag:
kan ik een box-shadow animeren?
https://www.sitepoint.com/css-box-shadow-animation-performance/#:~:text=In%20CSS%2C%20the%20box%2Dshadow,lagging%20when%20rendering%20the%20page.

syntax van box-shadow:
box-shadow: <x-offset> <y-offset> <spread> <blur> <color>;

om het leren van before en after heb ik deze video gekeken:
Before and After pseudo elements explained - part one: how they work
https://www.youtube.com/watch?v=zGiirUiWslI

zet geen psuedo elementen op afbeeldingen (werkt niet)

Het lukte me niet om de drop-shadow te animeren na 90 minuten te proberen. Zo zag mijn code eruit:
``body{`
    `padding: 0;`
    `margin: 0;`
    `background: #fff;`
`}`
`.shadow{`
    `position: relative;`
    `margin: 200px auto 0;`
    `width: 400px;`
    `height: 250px;`
    `background: linear-gradient(0deg,#000,#262626); /* voor het eerst gebruikt*/`
`}`

`.shadow::before{`
    `content: '';`
    `position: absolute;`
    `top: -2px;`
    `left: -2px;`
    `/* background: `
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(217deg, rgba(255,0,0,.8), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, rgba(0,255,0,.8), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(336deg, rgba(0,0,255,.8), rgba(0,0,255,0) 70.71%),    `
                `linear-gradient(217deg, hsl(325, 100%, 49%), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(217deg, rgba(255,0,0,.8), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(336deg, rgba(0,0,255,.8), rgba(0,0,255,0) 70.71%),    `
                `linear-gradient(217deg, hsl(325, 100%, 49%), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%); */`
    `/* background: linear-gradient(45deg,hsl(325, 100%, 49%),hsl(240, 100%, 50%),hsl(120, 100%, 50%),hsl(60, 100%, 50%),hsl(0, 100%, 50%)); */`
    `background: linear-gradient(45deg,#fb0094,#0000ff,#00ff00,#ffff00,#ff0000,#fb0094,#0000ff,#00ff00,#ffff00,#ff0000);`
    `background-size: 400%;`
    `width: calc(100% + 4px);`
    `height: calc(100% + 4px);`
    `z-index: -1;`
    `animation: animate 20s linear infinite;`
`}`
`@keyframes animate {`
    `0% {`
        `background-position: 0 0;`
    `}`
    `40% {`
        `background-position: 300% 0;`
    `}`
    `0% {`
        `background-position: 0 0;`
    `}`
`}`

`/* #boxshadow{`
    `height: 100px;`
    `width: 100px;`
    `background-color: white;`
    `box-shadow: 4px 8px 8px hsl(0deg 0% 0% / 0.38);`
`} */`

  `#blueDIV {`
    `position: relative;`
    `margin: 200px auto 0;`
    `width: 400px;`
    `height: 250px;`
    `background: linear-gradient(0deg,#000,#262626); /* voor het eerst gebruikt*/`
    `/* box-shadow: 4.0px 8.0px 8.0px hsl(0deg 0% 0% / 0.38); */`
  `}`

  `#blueDIV::before{`
    `content: '';`
    `position: absolute;`
    `top: -2px;`
    `left: -2px;`
    `/* background: `
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(217deg, rgba(255,0,0,.8), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, rgba(0,255,0,.8), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(336deg, rgba(0,0,255,.8), rgba(0,0,255,0) 70.71%),    `
                `linear-gradient(217deg, hsl(325, 100%, 49%), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%),`
                `linear-gradient(217deg, rgba(255,0,0,.8), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(336deg, rgba(0,0,255,.8), rgba(0,0,255,0) 70.71%),    `
                `linear-gradient(217deg, hsl(325, 100%, 49%), rgba(255,0,0,0) 70.71%),`
                `linear-gradient(127deg, hsl(240, 100%, 50%), rgba(0,255,0,0) 70.71%); */`
    `/* background: linear-gradient(45deg,hsl(325, 100%, 49%),hsl(240, 100%, 50%),hsl(120, 100%, 50%),hsl(60, 100%, 50%),hsl(0, 100%, 50%)); */`
    `/* box-shadow: 4.0px 8.0px 8.0px hsl(240, 100%, 50%),`
                `4.0px 8.0px 8.0px rgba(255,0,0,.8),`
    `; */`
    `background: linear-gradient(45deg,#fb0094,#0000ff,#00ff00,#ffff00,#ff0000,#fb0094,#0000ff,#00ff00,#ffff00,#ff0000);`
    `background-size: 400%;`
    `width: calc(100% + 4px);`
    `height: calc(100% + 4px);`
    `z-index: -1;`
    `animation: animate 20s linear infinite;`
`}`
`@keyframes animate {`
    `0% {`
        `background-position: 0 0;`
    `}`
    `40% {`
        `background-position: 300% 0;`
    `}`
    `0% {`
        `background-position: 0 0;`
    `}`
`}``

Daarom vroeg ik hulp aan Vasilis. Hij vertelde mij om veel simpeler te beginnen.
- Begin met een mislukte vuurpijl
- Wat doet de vuurpijl dan?
- volgende stap
- etc.

Mijn doel nu is om een vuurpijl die niet explodeert naar boven te laten gaan.

float kan je tekst om een afbeelding te laten gaan. thats it

multicolumn layout
maakt een layout net als een krant

columm: 15em; column mag maximaal 15em breed zijn en is super simpel om te implementeren.
voor tekst is het minder goed.

Speedcursus - layout van Vasilis:

**Flexbox** - zet dingen naast elkaar of onder elkaar (bedoeld als een lijn)
ziet er wel chaotisch uit

**Grid** - om dingen in een net grid te zetten.
defenieer een colom
grid-template-columns: 1fr 1fr 1fr 1fr (fr=fractie)
repeat(4, 1fr) = hetzelfde
repeat(auto-fill, minmax(10em, 1fr)

rijen kan je ook maken

animatie kan je met flexbox maken + animatie

optie om thuis te doen:
maak een kaart met een grid - oefening


**Font**
font-size: 2em
font-size: 20vw
font-size: clamp(1em, 10vw, 5em); // minimale grootte en maximale grootte

**position**
fixed
sticky = ander soort fixed.
wordt uit de flow gehaald
zodra de parent wordt weggescrolled, gaat de sticky weg.
paatjes kunnen mee met tekst
kan ook bottom sticky zijn


**writing-mode**: vertical-lr / sideways-lr

**zin breedte **tussen 20-40em

-----------------------------------------------------

**Moving features from js to css & html**
20 jaar ervaring
Plypane gratis voor een jaar uitproberen

_Kies de minst krachtige taal voor snellere laad tijd = meer sales_

***

`<label> <input type=checkbox>tekst</></>`

***

Bij img kan je geen pseudo elementen toevoegen

***

Appearance: none -> kan je een form stylen

***

`:checked (pseudo element) kan je een groene achtergrond toevoegen voor validatie`

`:focus-visible alleen nodig als je geen muis gebruikt`

`:focus (moet je uitschakelen)`

`outline: none;`

`outline-color: transparant`

***

**Datalist**
`<input list= framework/>`
`<datalist id-framework`
`<option>optie1</>`
`<option>optie2</></></>`

Dit kan je gebruiken als zoekbalk of suggesties binnen een bekend gebied
***

<input type=color>
input{ color-scheme: dark light;}

selecteert hij allen kleuren voor dark/light modes

***

Complex page transition
html { scroll-behavior: smooth; }
@media { perfered-reduced-motion: no-preference }

Als mensen last hebben van hun evenwicht kan je deze code inschakelen

***

`#my-target { scroll-margin-top 100px } (Stopt 100px voor de heading)`

`#my-target { outline: 10px solid red;`
`transition: 1s ease-in-out outline;`

Als je dus naar iets terug scrolled met een button zie je in 1x waar je bent

***

`div { position: reletive } `
`div > sticky { position: sticky; top: 50% }`
Als child 50% van het scherm is, blijft hij sticky. Adres boek is een voorbeeld: De letter blijft staan, de namen scroll je zo voorbij

**Carousel - scroll - snaping**
`.scroller { scroll-snap-type: x mandatory (x = x as; altijd eindigen op element)`
`scrol-snap-align: start, center, end;`

***

Lazy loading
`<img> src loading = lazy alt />` Niet in het begin als je scrolled wordt hij dus pas geladen > laadsnelheid gaat dus omhoog
moet het downloaden mag niet in de browser openen:
`<a href = .pdf download />`

***

**Accordions & modals**
`<details><summary><p>` wil je het al open hebben? `<details open>`

Wil je ze aanpassen in css?
summary:marker { font-size: ; content='' }
open summary:marker { bla }

***

**Popup via css**

`<dialog><form method=dialog> <h1> <button>` javascript code: `<bttn onclick=$$(dialog).showModal()>``show dialog` `</button>`
top layer = hoogste z-index
`dialog: backdrop { styling } (= popup die je kunt stijlen)`

***

**Select menu**

ieder onderdeel is stijlbaar `:part(button) :part(listbox)` options

***

**Container query**

`card img {`
`type: inline-size; flex: 00 50cqw (container query width)`


`@container (min-width: 400px) { .card { flex-direction:row; }}`
Voor meer informatie kijk op 12daysofweb.dev

:has parent stylen van een element
`<fieldset><label><input type: text>`
`form # alernate { display name; form:has (#other:checked) # { display block } `

meer weten: polypane

***

**Scrolling Animation**
overflow maken in css
snap, drag, reflectie
voorbeeld: bram.us

***
Mijn code:
css:
`div:nth-child(1) > div`
`{`
    `width: 2px;`
    `height: 50px;`
    `background-color: red;`
    `position: absolute;`
    `bottom: 0;`
    `left: 50vw;`
    `animation: vuurpijl 1s ease-in-out infinite;`
    `box-shadow: 0px 9px 0.4em red;`
`}`


`/* net als in premiere pro */`
`@keyframes vuurpijl {`
    `0% {`
        `transform: translate(0,0%);`
    `}`
    `100% {`
        `transform: translate(0,-50vh);`
    `}`
`}`

![image](https://user-images.githubusercontent.com/90199203/219598862-b5eb2f5c-7328-4d25-92cf-eec1bbe569f2.png)





