_Welcome to the kino-bio-projekt wiki!_

# Mötesanteckningar
## 7/02/25 
Vi mergar det sista och Henrik gör sedan en build på allt.

## 6/02/25 
Vi kollar igenom den sista PR och ska merga allt och sedan debugga.

## 5/02/25
Vi går igenom hur API dokumentationen ska se ut, vilket Alfred postar ett förslag i vårt discord.
alla tycker att det ser bra ut.

vad som ska göras härnäst:
merga det sista PR
fixa css på hemsidan för nya features 
göra klart dokumentationen. Följ Alfreds tips i Discord.
gör en npm build
lägg till await på rad 9 i filen API.js gjort på min PR med documentation //Henrik

## 4/02/25


## 3/02/25
Vi går igenom PR. Alla får presentera och demonstrera vad de gjort. De som känner sig redo att merga sina PR till main gör det.

Vad som ska göras härnäst: 
Debugga efter merges.
(Jenny) vill förbättra sin kod och struktur och skriva nya test.
(Patrik som varit sjuk) kommer skicka in en PR med sitt arbete.
(Alfred) Uppdelningen i sidor (s.k. paginering) ska testas på något sätt
Skapa en README.md med dokumentation för API. 
Sortera alla filer/mappar för snyggare filstruktur.
Vi återkommer gällande VG-uppgifter. 


## 31/01/25
Vi sammanfattar kort vad vi gjort och bestämmer att vi kommer att höras via Discord under helgen.  

## 30/01/25

Vi börjar med att prata om hur våra uppgifter har gått.

Jenny - har skapat en funktion som kommer hämta filmer från vårt CMS och som kommer att filtrera filmerna de närmaste fem dagarna och max visa 10 filmer. Kommer även att visa plats och tid. Jag ska därefter koppla ihop detta till CMS som Kirill skapat.
Henrik -fortsätt arbeta med att bygga logic för visningstider på enskild movie  har byggt ett api och startat med att bygga testet
Alfred - Jag kommer se över att få paginering att fungera på reviews rutan i detaljsidan för enskilda filmer. Samt se över hur jag ska kunna testa detta. Jag kommer även försöka koppla det till Kirills cmsAdapter.
Patrik - ligger efter pga sjukdom. Jobbar ikapp i helgen med att hämta recensioner och filtrera ut senaste 30 dagarna och beräkna snittbetyg per film. 

## 29/01/25
Vi diskuterar uppgiften och hur vi ska bemöta den. Kommer fram till att vi tolkat det som att vi ska skapa en slags ‘växel’/adapter (som typ Bruno) för att fetcha plankton-API:erna. Vi misstänker att ‘växeln’/adaptern ska ligga i en egen fil (lite likt server.js).
Vi bestämmer att börja programmera front-end och lägga upp strukturen för våra sidor. Vi avvaktar lite med back-end-delen.

Inför morgondagen ska vi ha kollat upp några videor om hur API fungerar och hur man designar det.

![Skärmbild 2025-02-02 202553](https://github.com/user-attachments/assets/c078626b-3874-4174-8579-7295f8690c13)
Patrik kom med detta som ett förslag för hur vi ska lägga upp vår api.


/api/reviews
/api/reviews/id

/api/movies/:movieId
reviews
klient fetch() -> backend fetch -> cms

Link till [github-Project](https://github.com/users/Klumpish/projects/5)

## 28/01/25

Vi tog Henriks repo, och vi behövde installera Node-fetch, Nodemon och Cross-env för att få det att fungera. För att starta projektet behöver man kör npm start då startas både nodemon server.js och vite

Vi gör en board på Github Projects för den här uppgiften.

Vi börjar skapa kort för uppgifterna som ligger i Github Projects. 

Vi röstar för daily standup - kl 11.00 med undantag för dagar då föreläsningen krockar med standup. I sådana fall blir mötet efter föreläsningen.

Under detta möte säkerställer vi att alla kan få igång det repo vi valt.