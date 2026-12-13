FFV200 QUIZ SOM APP PÅ IPHONE

Det här paketet gör quizet till en webbapp (PWA). När du publicerat det via GitHub Pages får du en webbadress. Öppna den i Safari på iPhone och lägg till den på hemskärmen. Appen öppnas då i ett eget fönster och fungerar offline efter att den har laddats in första gången.

DEL 1. PUBLICERA MED GITHUB PAGES

Du behöver ett kostnadsfritt GitHub-konto. Gör helst detta på en dator.

1. Gå till https://github.com och logga in.
2. Tryck på plustecknet uppe till höger och välj New repository.
3. Skriv exakt eller valfritt namn, till exempel ffv200-quiz.
4. Välj Public.
5. Markera Add a README file om GitHub erbjuder valet.
6. Tryck på Create repository.
7. Öppna det nya repot.
8. Välj Add file och därefter Upload files.
9. Packa upp ZIP-filen du fått. Ladda upp ALLT INNEHÅLL i mappen FFV200_iPhone_PWA, inte själva ZIP-filen och inte den överordnade mappen.
10. Kontrollera att index.html ligger direkt på repots första sida. Där ska även manifest.webmanifest, service-worker.js och mapparna icons finnas.
11. Skriv exempelvis "Publicera FFV200 Quiz" i fältet Commit changes och tryck Commit changes.
12. Öppna Settings i repot.
13. Välj Pages i vänstermenyn.
14. Under Build and deployment väljer du Deploy from a branch.
15. Under Branch väljer du main och mappen /(root). Tryck Save.
16. Vänta någon minut. Uppdatera sidan Pages. GitHub visar då en länk, normalt i formatet https://DITT-GITHUB-NAMN.github.io/ffv200-quiz/.
17. Öppna länken och kontrollera att quizet visas.

VIKTIGT: Ladda upp filerna och mapparna med samma struktur. Flytta inte index.html in i en undermapp. GitHub Pages måste kunna hitta index.html direkt i root.

DEL 2. LÄGG TILL PÅ IPHONE-HEMSKÄRMEN

1. Öppna den publicerade GitHub Pages-länken i Safari på iPhone. Använd Safari, inte en webbläsare inuti en annan app.
2. Tryck på Dela-symbolen, fyrkanten med pil uppåt.
3. Scrolla i delningsmenyn och välj Lägg till på hemskärmen. Om valet inte syns, scrolla längre ned eller tryck på Redigera åtgärder.
4. Skriv FFV200 Quiz som namn.
5. Aktivera Öppna som webbapp om alternativet visas.
6. Tryck på Lägg till.
7. Öppna ikonen FFV200 Quiz från hemskärmen.

DEL 3. ANVÄND OFFLINE

1. Öppna appen med internet första gången och låt sidan laddas klart.
2. Gå igenom quizet medan du har internet så att appens filer hinner sparas lokalt.
3. Stäng appen och slå på flygplansläge som test.
4. Öppna FFV200 Quiz från hemskärmen. Quizet ska nu fungera utan internet.

Om du uppdaterar quizet på GitHub behöver du öppna appen med internet igen så att den nya versionen hämtas. Om den gamla versionen ligger kvar, stäng webbappen helt och öppna den igen efter en stund.

SPARAD STATISTIK

Quizets statistik sparas lokalt i webbläsaren på den enhet där du använder quizet. Den synkas inte automatiskt mellan iPhone, iPad och dator. Rensa inte Safari-webbplatsdata om du vill behålla statistiken.

FELSÖKNING

- Om GitHub-länken visar 404: kontrollera Settings > Pages, att main och /(root) är valda och att index.html ligger i repots rot.
- Om hemskärmsvalet saknas: kontrollera att sidan är öppen i Safari på iPhone.
- Om offline-läget inte fungerar: öppna sidan med internet, vänta tills den laddats klart och testa igen.
- Om du ändrar filer: ladda upp de ändrade filerna till samma plats i repot och gör en ny commit.

Integritet: Ett publikt GitHub-repo gör quizfilerna offentligt tillgängliga för alla som har länken eller hittar repot. Quizets lokala statistik laddas inte upp till GitHub.
