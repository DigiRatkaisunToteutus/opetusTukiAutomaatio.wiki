# Tässä omat asennusmuistiinpanot
Toivottavasti nämä auttavat. 
1. Perusohjeet on [robotfameworks sivut](https://robotframework.org/?tab=1#getting-started)
1. Asensin itse python version 3.9.13. löytyy  
    * Syy: viimeisin versio aiheutti ongelmia webdrivermanager kirjaston kanssa
    * https://www.python.org/downloads/release/python-3913/
    * asenna, muista laittaa polkuun eli ruksi siihen boksiin.
    * aja python --version komentotulkissa varmistaaksesi että on asennettu ok
2. robot framework asennus: pip install robotframework
    * robot --version
3. selenium-kirjasto: pip install --upgrade robotframework-seleniumlibrary

5. Tulosta path-muuttujan sisältö komentorivillä
   * echo %PATH%
   * ota muistiin seuraavan kaltainen hakemisto C:\Users\<KÄYTTÄJÄTUNNUKSESI>\AppData\Local\Programs\Python\Python39\Scripts\

4.  käytä web driver manager
   * **ÄLÄ sittenkään käytä tätä, tee käsin**. Minulla tämä kuitenkin on asennettuna ja nuo komennot ajettuna. (saattaa vaikuttaa siihen että toimii) 
   * pip install webdrivermanager   
   * webdrivermanager firefox chrome --linkpath /polku/johon/haluat/asentaa
   * **HUOM** tässä välissä chrome yllättäen päivittyi ja webdrivermanager ei löytänyt oikeaa versiota ajurista
6. Katso chromen versio: oikea ylänurkka ... -> ohje-> tietoja google chromesta. ota numero talteen
7. Hae chrome ajuri: https://googlechromelabs.github.io/chrome-for-testing/
   * etsi sivulta versionumerolla. Lataa chromedriver 
   * kopioi se 5 kohdassa etsimääsi kansioon. 

# VSCode-editorin robot framework lisäosan asennus
* Robot framework ohjeissa sanotaan ettei saa olla kuin yksi plugin asennettuna. 
* Käytän itse tätä: Robot Framework Language Server v1.13.0 Robocorp

![kuva](https://github.com/user-attachments/assets/3159735d-de57-44b3-9905-46fd6c569239)


* seuraavat plugin kuvien "piirtelyyn" https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid
* robot frameworkin virallisa ohjesivuja
   * https://docs.robotframework.org/docs/getting_started/ide#visual-studio-code
   * https://docs.robotframework.org/docs/getting_started/ide 

# VSCode output hakemiston konfigurointi
Launch.json muokkaus. 
![kuva](https://github.com/user-attachments/assets/9f1a9e9a-ce15-4e82-b80c-ca25daff33f5)
![kuva](https://github.com/user-attachments/assets/3b28a3a4-2c3c-4b9b-8a1a-68af27afdd70)
Aukeaa seuraava
![kuva](https://github.com/user-attachments/assets/f4e1965d-0542-4cdf-9cf8-2eddab2fa789)
Kirjoita sihen "robot framework". Aukeaa launch.json. Muokkaa "args" esitetyllä tavalla. Nyt loki ja raportti tiedot menevät oikeaan osoitteeseen. 

````
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "robotframework-lsp",
            "name": "Robot Framework: Launch .robot file",
            "request": "launch",
            "cwd": "^\"\\${workspaceFolder}\"",
            "target": "^\"\\${file}\"",
            "terminal": "integrated",
            "env": {},
            "args": ["--outputdir", "Output"]
        }
    ]
}

````

