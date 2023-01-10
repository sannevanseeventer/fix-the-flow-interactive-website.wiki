
<h3>Analyseren</h3>
Tijdens de sprint review met de opdrachtgever heb ik fijne feedback mogen ontvangen over de gemaakte pagina's en de test. Deze sprint draait om het ontwerpen van een interactieve website of component. Ik was al bezig met het ontwerpen van een test voor Vini Mini en ben daarmee doorgegaan.  
 

<h3>Ontwerpen</h3>
Ik ben begonnen met een duidelijke wireflow met alle schermen van de test. Hierdoor werd het steeds meer duidelijk hoe ik de test voor mij zag. Omdat de basis al stond heb ik niet heel veel schetsen meer gemaakt op de wireflow na. 
<br>
<br>

![schermen2](https://user-images.githubusercontent.com/112857444/209220897-15415886-1179-40d6-9699-d7a47aaa1b37.png)

<br>

<img width="1508" alt="Schermafbeelding 2022-12-08 om 13 33 37" src="https://user-images.githubusercontent.com/112857444/206493835-e5d5962c-820f-43b8-ae08-96922dc22a98.png">


<br>
<br>

<h3>Bouwen</h3>
Bij het bouwen ben ik mobile first begonnen en helemaal vanaf 0. Ik heb kleine dingen aan het ontwerp aangepast. Op de eerste pagina heb ik een mogelijkheid gegeven om door te gaan zonder de test te voldoen en kan je het delen van persoonsgegevens accepteren. Daarnaast heb ik feedback verwerkt van de opdrachtgever: in plaats van het woord 'Mini' komt er nu de naam van het kindje te staan wat bij de eerste vraag wordt ingevuld. Ook heb je bij de laatste pagina van de test de mogelijkheid om een account aan te maken, maar dit is nu niet meer verplicht.
<br>
<br>

```js
 
// NAME MINI//

const txt1 = document.getElementById('tbuser');
const btn1 = document.getElementById ('btn1');
const out1 = document.getElementById ('output1');
const out2 = document.getElementById ('output2');
const out3 = document.getElementById ('output3');
const out4 = document.getElementById ('output4');

function fun1 () {
  out1.innerHTML = "Wat is de geboortedatum van " + txt1.value + "?";
  out2.innerHTML = "Is " + txt1.value + " je eerste kindje?";
  out3.innerHTML = "Heeft " + txt1.value + " ooit een acute allergische reactie gehad na het eten?  ";
  out4.innerHTML = "Heeft " + txt1.value + " Eczeem?";
}

btn1.addEventListener ('click', fun1);
``` 


<h3>Integreren</h3>
De site staat online op Github en kan worden bekeken.  

<h3>Testen</h3>
<h4>Usertest:</h4><br>
<br>
<strong>Taken:</strong><br>
1. Ga naar de test en doorloop deze. 
2. Accepteer de privacy verstrekking.
3. Maak een account aan.

<strong>Scenario's:</strong><br>
1. Je hebt een dochter die waarschijnlijk allergisch is voor pinda en bent geïnteresseerd in Vini Mini. Je wilt informatie krijgen over welk product het best past bij jouw dochter en vult daarom de test in. 
2. Je vindt het goed dat je persoonlijke gegevens worden gedeeld om zo beter geholpen te kunnen worden.
3. Je wilt graag na het invullen van de test een overzichtelijke omgeving waarin alle informatie duidelijk beschreven staat en makkelijk terug te vinden is. Je maakt een account aan. 

Omdat de test nog niet verder gaat dan deze interactiviteit zijn de taken en scenario's beperkt, maar deze 3 scenario's hebben mij goed inzicht gegeven in hoe een gebruiker de test ervaart. 

<strong>Uitkomst:</strong> <br>
<br>
De test was makkelijk te vinden en het doorlopen verliep op zich soepel. Er waren 2 dingen waar ik door de user test ben achtergekomen. Bij de laatste pagina was geen terugknop meer om de vragen te controleren, wil je terug moest je de hele test opnieuw doorlopen. Dit is natuurlijk erg vervelend. Dit moet zeker aangepast worden. Ook ben ik erachter gekomen dat mijn aangepaste element (dat de naam mee verandert en terugkomt in de volgende vraag) alleen werkt bij het klikken op de "volgende vraag" knop en niet bij het klikken op enter. Hier was ik zelf niet achter gekomen als ik geen user test had gedaan. 
  