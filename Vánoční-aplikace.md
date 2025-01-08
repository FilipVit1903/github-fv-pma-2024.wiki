# Vánoční aplikace 🎄

Tato aplikace s vánoční tématikou byla vytvořena v rámci předmětu PMA 2024/2025 a obsahuje:
- **Odpočet do Vánoc**: Zobrazuje dny, hodiny, minuty a sekundy do Štědrého dne dle aktuálního času a datumu.
- **Vánoční přání**: Generuje náhodná vánoční přání a umožňuje zobrazit další přání stisknutím tlačítka.
- **Vánoční kvíz**: Obsahuje 7 otázek s vánoční tematikou.
- **Historie výsledků**: Ukládá a zobrazuje výsledky kvízu.

Zde popsaný postup bude navádět pouze k vytvoření funkčnosti aplikace, následné stylizování, zde nebude popisováno

## 1. Vytovření layoutu
Do `activity_main.xml` přidáme `FrameLayout`, do kterého budeme dynamicky načítat obsah z ostatních xml layoutů.
```
<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/container"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />

```
## 2. Vytvoření homepage layoutu
* Vytvoříme si layout homepage.xml, který bude naše domovská stránka
* přidáme funkci showHomePage, která nám zajistí zobrazení stránky jako defaultní
```
//Homepage (nemáme jako activity_main)
    private fun showHomePage() {
        val inflater = LayoutInflater.from(this)
        val homeView = inflater.inflate(R.layout.homepage, null)
        val countdownTimer: TextView = homeView.findViewById(R.id.countdownTimer)
        
        // Odpočet
        startCountdown(countdownTimer)

        replaceView(homeView)
    }
```
## 3. Časový odpočet do Vánoc
* V homepage.xml si vytvoříme TextView pro zobrazení nadpisu a odpočtu

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    android:gravity="center"
    android:background="@drawable/background">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Do Vánoc nám zbývá ještě"
        android:textColor="@color/white"
        android:textAlignment="center"
        android:layout_marginBottom="16sp"
        android:textSize="18sp"/>

    <TextView
        android:id="@+id/countdownTimer"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Odpočet do Vánoc"
        android:textSize="18sp"
        android:paddingHorizontal="20sp"
        android:paddingVertical="14sp"
        android:textAlignment="center"
        android:background="@drawable/bcg_green_rad"
        android:textColor="#1d1d34"
        android:textStyle="bold"
        android:layout_marginBottom="16dp" />
  
</LinearLayout>
```
* Přidáme fun startCountDown, která nám zajistí inicializaci aktuálního času a datumu a následný odpočet do štědrého dne
```
//Odpočet
    private fun startCountdown(countdownText: TextView) {
        val timer = Timer()
        timer.schedule(object : TimerTask() {
            override fun run() {
                val currentTime = Calendar.getInstance()
                val christmas = Calendar.getInstance().apply {
                    set(Calendar.MONTH, Calendar.DECEMBER)
                    set(Calendar.DAY_OF_MONTH, 25)
                    set(Calendar.HOUR_OF_DAY, 0)
                    set(Calendar.MINUTE, 0)
                    set(Calendar.SECOND, 0)
                }

                if (currentTime.after(christmas)) {
                    christmas.add(Calendar.YEAR, 1)
                }

                val diff = christmas.timeInMillis - currentTime.timeInMillis
                val days = diff / (1000 * 60 * 60 * 24)
                val hours = (diff / (1000 * 60 * 60)) % 24
                val minutes = (diff / (1000 * 60)) % 60
                val seconds = (diff / 1000) % 60

                val countdownTextStr = "$days dní, $hours hodin, $minutes minut, $seconds sekund"
                runOnUiThread {
                    countdownText.text = countdownTextStr
                }
            }
        }, 0, 1000)
    }
```