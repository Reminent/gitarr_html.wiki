Steg 1:
Gå in i Issues på github hemsidan, där finns en lista över allt som ska göras på projektet. Välj ett issue och gör en kommentar att du har valt att jobba med den och på vänster sida så finns det ett fält med "assignee" där du väljer dig själv.

steg 2:
gå tillbaka till huvudsidan. Där finns en drop down meny som heter "Branch" där du skriver in namnet på det issue du tagit och skapar en ny branch baserat på "Master".

Steg 3:
Öppna netbeans. Gå in på Team menyn och välj Git->Clone.
på första sidan måste du skriva "Repository URL" och "Clone into". repository url får du från github projektets huvudsida, där finns en HTTPS drop down meny och bredvid den är adressen. Använd sedan ditt github användarnamn och lösen för User och Password.
Clone into är vart du vill spara projektet på din dator. 
Nästa sida väljer du vilka branches du vill ladda ned. det borde räcka med den branch du just skapade.
På sista sidan behöver du inte ändra något, bara klicka Finish.

Steg 4:
Gå in på Team->Branch/tag->Switch To Branch.. och se till så att du har valt den branch du just skapade. Skriv den kod du ska skriva och se till så att det fungerar. När det är klart och ska laddas upp på github så går du in på "Team" menyn i netbeans och sedan "Commit". Skriv en beskrivning på vad du har gjort och klicka sedan på commit. När det är klart gå i på Team->Remote->Push. välj "Remote Name" som origin, checka i "Persistent Remote" och använd samma repository URL som du använde för att ladda ned i steg 3 i "Repository URL". Välj sedan vilken branch som ska laddas upp och sedan vilken remote branch som ska uppdateras (kommer antagligen vara samma), klicka finish.

Steg 5:
För att slå ihop den branch du skapade gå in på githubs hemsida och gå in på den gröna knappen "Compare & pull requests". Där får du välja vilka branches som ska slås ihop, "Base" ska vara master och compare ska vara den branch du arbetat på. Om det står att dom kan automatiskt merga skriv en titel på mergen och en beskrivning och skapa pull request. Om det inte går måste det göras manuellt och i så fall hör av dig till oskar/johan så tittar vi på det.