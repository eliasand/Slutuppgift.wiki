## För att installera AD
När du är inne i serverhanteraren klicka på __Lägg till roller och funktioner__ knappen.  
Tryck __nästa__ i Innan du börjar delen.  
Lämna "Rollbaserad eller funktionsbaserad installation" intryckt och tryck __nästa__.  
Hitta rätt server i listan om det finns flera alternativ. Markera den och tryck på __nästa__.  
När du ska välja serverroller välj "Active Directory Domain Services", om Guiden Lägg till roller och funktioner kommer upp tryck på __lägg till funktioner__. Klicka sen på __nästa__.  
I funktioner behöver du inte ändra på något. Tryck bara på __nästa__.  
I AD DS tryck på __nästa__.  
Nu ska du bekräfta installationen genom att trycka på __installera__.  
När installationen är klar tryck på __stäng__.  

### Nu är AD installerat
En gul triangel borde nu synas bredvid en flagga i den övre delen av serverhanteraren. Tryck på flaggan.  
Det borde stå att konfiguration behövs till AD DS. Tryck på __ Befordra den här servern till en domänkontrollant__.  
Välj __lägg till ny skog__ och skriv i fältet vad ditt rotdomännamn ska vara.Jag valde (Viktors.Vinklar).  
Klicka på __nästa__.  
I "Alternativ för domänkontrollant" välj rätt funktionsnivåer. Välj också lösenord. Jag valde(@dmin908). Tryck på __nästa__.   
Tryck på __nästa i "DNS-alternativ".  
Välj NetBIOS-domännamn. Jag har valt (VIKTORS). tryck __nästa__.  
I "sökvägar" kan man låta allt vara som det är och klicka på __nästa__.  
I "Granskningsalternativ" kan man läsa om valen man har gjort och om något ska ändras, om allt är rätt tryck på __nästa__.  
Om du nu inte har några problem kan du trycka på __installera__.

## Nu är AD:et konfigurerat
  
## Nu ska vi Fixa OU delen
I serverhanteraren tryck på __AD DS__ på den vänstra sidan. Högerklicka på den server som du vill skapa Ditt OU i. Tryck sen på __Active Directory -- användare och datorer__.   
Tryck in dig till rätt skog som borde visas på vänstra sidan. Högerklicka sen i den tomma ytan, dra sen musen till __nytt__ och sen tryck på __organisationsenhet__.  
Nu ska du kunna välja ett namn på din OU. Jag valde (Umeå).  
Klicka sen på __OK__.  
Du borde nu vara i ditt OU. Högerklicka i det tomma området och gör samma sak men tryck nu på __Grupp__.  
Välj nu ett gruppnamn. Jag valde (Users), tryck sen __OK__. Jag gjorde också gjort en grupp som heter (Computers) och en som heter (Servers), alla i samma OU.  
Skapa också en organisationsenhet som kan användas som kan användas som behållare av användare och datorer.  
I behållaren ska vi skapa en användare. högerklicka i organisationsenheten och i "nytt" tryck på __Användare__.  
En användare behöver ett namn, ett användarnamn och ett lösenord.  
Jag skapade också tre andra grupper (Arkitekter, Admin och Ekonomi), det gjorde jag på samma sätt som dem andra grupperna.  
För att sätta en användare i en grupp dubbelklicka på en användare och på __medlem i__. Tryck på __Lägg till...__ och skriv in gruppen som användaren ska vara i i textfältet. Om man är osäker på om man har skrivit rätt kan man trycka på __Kontrollera namn__. Klicka sen på __OK__.  

Nu borde allt vara installerat och skapat.