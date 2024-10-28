# Možnosti a principy ukládání dat pro Android aplikace

## Shared Preferences

* Shared Preferences jako úložiště dat se používají v případech, kdy můžete v aplikaci ukládat data v párech **klíč-hodnota** a potřebujete, aby tato data zůstala zachována i po zavření aplikace, například uživatelské předvolby aplikace. 
* Předpokládejme, že máte vytvořenou aplikaci pro počasí a umožňujete uživateli vybrat si v aplikaci jako **předvolbu **jednotku stupeň Celsia nebo Fahrenheita. A nechcete, aby ji uživatel vybíral pokaždé, když otevře vaši úžasnou aplikaci pro počasí. 

`SharedPreferences preferences = getSharedPreferences("ThemePrefs", Context.MODE_PRIVATE);
SharedPreferences.Editor editor = preferences.edit();
editor.putString("theme", "dark");
editor.apply();`

## Internal Storage

* Interní úložiště je typ úložiště, které je určeno pro samotnou aplikaci. 
* Soubory zde uložené jsou soukromé pro danou aplikaci a nejsou přístupné jiným aplikacím ani uživatelům bez přístupu root. 
* Tento typ úložiště se často používá pro ukládání citlivých dat.

`String configData = "App configuration data.";
try {
    FileOutputStream fos = openFileOutput("config.txt", Context.MODE_PRIVATE);
    fos.write(configData.getBytes());
    fos.close();
} catch (IOException e) {
    e.printStackTrace();
}`

## External Storage

* Externí úložiště systému Android lze použít k zápisu a ukládání dat, čtení konfiguračních souborů atd. 
* Všechny aplikace mohou číst a zapisovat soubory umístěné na externím úložišti a uživatel je může odstranit. 
* Nejprve musíme zajistit, aby aplikace měla oprávnění ke čtení a zápisu dat na kartu SD uživatele, takže otevřeme soubor **MainActivity.xml** a přidáme následující oprávnění:
> `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>`

`String imageData = "Image data to be saved.";
File file = new File(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_PICTURES), "downloaded_image.jpg");
try {
    FileWriter writer = new FileWriter(file);
    writer.append(imageData);
    writer.flush();
    writer.close();
} catch (IOException e) {
    e.printStackTrace();
}`

## SQLite Database

* SQLite se používá k lokálnímu ukládání strukturovanějších dat v mobilní aplikaci, slouží k ukládání strukturovaných dat jako v RDBMS
* Poskytuje podobné funkce jako MySQL nebo jiná SQL databáze, ale s omezenou funkčností. 
* Některé funkce, jako jsou uložené procedury, nejsou k dispozici. 
* SQLite je velmi užitečný, pokud chcete ve své androidové aplikaci ukládat složitá data nebo velké množství dat, která může aplikace využít k zajištění lepšího uživatelského prostředí.

`SQLiteDatabase database = dbHelper.getWritableDatabase();
ContentValues values = new ContentValues();
values.put("username", "JohnDoe");
values.put("email", "john.doe@example.com");
long newRowId = database.insert("user_table", null, values);`

## DataStore

* Jetpack DataStore je řešení pro ukládání dat z knihoven Jetpack pro Android, které má nahradit rozhraní API SharedPreferences. 
* Poskytuje konzistentnější a efektivnější způsob ukládání a načítání dat v aplikacích Android.
* Sdílené předvolby se používaly k ukládání malého množství dat, která by byla ve formátu dvojice klíč-hodnota. 
* Pokud jde o Datastore, nový způsob ukládání malého množství dat, který je vytvořen pro asynchronní, konzistentní a transakční ukládání dat. 
* Datastore je postaven nad Kotlin Coroutines a Flow, který je velkým zastáncem asynchronního programování.

`val dataStore: DataStore<Preferences> = context.createDataStore(name = "session_data")`
`dataStore.edit { sessionData ->`
    `sessionData[KEY_USER_ID] = "12345"`
    `sessionData[KEY_AUTH_TOKEN] = "abcdef123456"`
`}`