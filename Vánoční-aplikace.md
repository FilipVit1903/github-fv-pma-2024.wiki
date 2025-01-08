# 🎄 Vánoční aplikace 🎄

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
* Do `MainActivity.kt` přidáme fun `startCountDown`, která nám zajistí inicializaci aktuálního času a datumu a následný odpočet do štědrého dne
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
## 4. Náhodná přání
Do `homepage.xml` vložíme TextView a Button pro zobrazení a přegenerování náhodného vánočního přání
```
<TextView
        android:id="@+id/randomWish"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="18sp"
        android:textColor="@android:color/white"
        android:text="Veselé Vánoce!" />

    <Button
        android:id="@+id/btnNextWish"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Další přání"
        android:layout_marginTop="16dp"
        android:layout_marginBottom="28sp"
        android:layout_gravity="center" />
```
V MainActivity.kt vytvoříme list se seznamem jednotných přání
```
//Získání náhodného přání
    private fun getRandomWish(): String {
        val wishes = listOf(
            "Veselé Vánoce a šťastný nový rok!",
            "Přejeme klidné a pohodové Vánoce!",
            "Užijte si svátky plné radosti a lásky!",
            "Šťastné a veselé Vánoce přejeme!"
        )
        return wishes.random()
    }
```
Do funkce showHomePage přidámé values bro TextView a button a následně jejich spuštění
```
//Homepage (nemáme jako activity_main)
    private fun showHomePage() {
        val inflater = LayoutInflater.from(this)
        val homeView = inflater.inflate(R.layout.homepage, null)
        val countdownTimer: TextView = homeView.findViewById(R.id.countdownTimer)
        val randomWish: TextView = homeView.findViewById(R.id.randomWish)
        val btnNextWish: Button = homeView.findViewById(R.id.btnNextWish)
       
        // Odpočet
        startCountdown(countdownTimer)

        // Náhodné přání
        randomWish.text = getRandomWish()

        //Další přání
        btnNextWish.setOnClickListener {
            randomWish.text = getRandomWish()
        }

        replaceView(homeView)
    }
```
## 5. Vánoční kvíz
Vytvoříme `fragment_quiz.xml`, kde budeme mít pole pro otázku, odpovědí a talčítko pro přepnutí otázky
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
        android:id="@+id/questionText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Otázka"
        android:textSize="18sp"
        android:textAlignment="center"
        android:textColor="@android:color/white"
        android:layout_marginBottom="16dp" />

    <RadioGroup
        android:id="@+id/answersGroup"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:layout_marginBottom="16dp">
    </RadioGroup>

    <Button
        android:id="@+id/btnNext"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="24sp"
        android:text="Další otázka" />
    
</LinearLayout>
```
Vytvoříme si list otázek v kotlin formátu Question("Otázka", listOf("Odpovědi") _správná odpověd vyjádtřená numericky_)
```
 //Otázky pro kvíz
    private val questions = listOf(
        Question("Kde se tradičně pečou perníčky?", listOf("V troubě", "Na grilu", "V mikrovlnce"), 0),
        Question("Jakou barvu má Santa Clausův oblek?", listOf("Modrou", "Červenou", "Zelenou"), 1),
        Question("Kdy slavíme Štědrý den?", listOf("24. prosince", "25. prosince", "31. prosince"), 0),
        Question("Kdo tradičně nosí dárky v České republice?", listOf("Ježíšek", "Santa Claus", "Děda Mráz"), 0),
        Question("Který den se tradičně zdobí vánoční stromeček v Česku?", listOf("24. prosince", "6. prosince", "1. prosince"), 0),
        Question("Jaký druh ryby je tradičně servírován na Štědrý den?", listOf("Treska", "Kapr", "Losos"), 1),
        Question("Co se tradičně lije během českých Vánoc pro věštění budoucnosti?", listOf("Vosk", "Olovo", "Zlatý písek"), 1)
    )
```
Mimo funkci (protože budeme používat vícekrát) si také definujeme indexy otázek a správné odpovědi
```
// Indexy otázek a správně odpovědi
    private var currentQuestionIndex = 0
    private var correctAnswers = 0
```
Funkce pro nastavení otázky a jejich odpovědi
```
//Nastavení otázky
    private fun setupQuestion(questionText: TextView, answersGroup: RadioGroup) {
        val question = questions[currentQuestionIndex]
        questionText.text = question.text
        answersGroup.removeAllViews()

        question.options.forEachIndexed { index, option ->
            val radioButton = RadioButton(this)
            radioButton.text = option
            radioButton.id = index

            // Změna barvy textu
            radioButton.setTextColor(resources.getColor(android.R.color.white, theme))

            answersGroup.addView(radioButton)
        }
    }
```
Dále budeme chtít znát výsledek kvízu a to nám zajistí funkce `showResultDialog`, která nám na konci kvízu ukáže dialogové okno s výsledky, které budeme později ukládat
```
//Výsledek kvízu
    private fun showResultsDialog() {
        saveQuizResult(correctAnswers, questions.size)

        val builder = AlertDialog.Builder(this)
        builder.setTitle("Výsledek kvízu")
        builder.setMessage("Správně jste odpověděli na $correctAnswers z ${questions.size} otázek.")

        builder.setPositiveButton("Hrát znovu") { _, _ ->
            currentQuestionIndex = 0
            correctAnswers = 0
            showQuizPage()
        }

        builder.setNegativeButton("Zpět na úvodní stránku") { _, _ ->
            showHomePage()
        }

        val dialog = builder.create()
        dialog.show()
    }
```
Nyní máme připravený základní kvíz a budeme ho potřebovat spustit a nakonfigurovat pomocí funkce `showQuizPage`
```
//Start kvízu
    private fun showQuizPage() {
        val inflater = LayoutInflater.from(this)
        val quizView = inflater.inflate(R.layout.fragment_quiz, null)

        val questionText: TextView = quizView.findViewById(R.id.questionText)
        val answersGroup: RadioGroup = quizView.findViewById(R.id.answersGroup)
        val btnNext: Button = quizView.findViewById(R.id.btnNext)

        setupQuestion(questionText, answersGroup)

        btnNext.setOnClickListener {
            val selectedOption = answersGroup.checkedRadioButtonId
            if (selectedOption == -1) {
                Toast.makeText(this, "Vyberte odpověď", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            if (selectedOption == questions[currentQuestionIndex].correctAnswer) {
                correctAnswers++
            }

            currentQuestionIndex++
            if (currentQuestionIndex < questions.size) {
                setupQuestion(questionText, answersGroup)
            } else {
                showResultsDialog()
            }
        }

        replaceView(quizView)
    }
```
### Ukládání výsledů kvízu pomocí SharedPreferences
Definice preferencí přidáme do `MainActivity.kt`
```
// Konfigurace preferencí
    private val PREFS_NAME = "quiz_results_prefs"
    private val RESULTS_KEY = "quiz_results"
```
Ukládat výsledky kvízu budeme pomocí SharedPreferences
Přidáme funkci `saveQuizResult`
```
 // Uložení výsledků
    private fun saveQuizResult(correct: Int, total: Int) {
        val sharedPreferences = getSharedPreferences(PREFS_NAME, MODE_PRIVATE)
        val results = sharedPreferences.getStringSet(RESULTS_KEY, mutableSetOf())?.toMutableSet() ?: mutableSetOf()

        // Formátování data s českou lokalizací
        val dateFormat = SimpleDateFormat("d. MMMM yyyy", Locale("cs", "CZ"))
        val currentDate = dateFormat.format(Date())

        // Formátovaný výsledek
        val newResult = "Správně: $correct z $total (dokončeno $currentDate)"
        results.add(newResult)

        sharedPreferences.edit().putStringSet(RESULTS_KEY, results).apply()
    }
```
Nyní se nám výsledky ukládají, ale nemůžeme si je zobrazit, funkce `loadQuizResult` nám zajistí načtení výsledků do layoutu, který si později vytvoříme
```
 // Načtení výsledků
    private fun loadQuizResults(): List<String> {
        val sharedPreferences = getSharedPreferences(PREFS_NAME, MODE_PRIVATE)
        return sharedPreferences.getStringSet(RESULTS_KEY, emptySet())?.toList() ?: emptyList()
    }

    // Zobrazení výsledků
    private fun showResultsPage() {
        val inflater = LayoutInflater.from(this)
        val resultsView = inflater.inflate(R.layout.results, null)

        val resultsList: LinearLayout = resultsView.findViewById(R.id.resultsList)
        val btnBackToHome: Button = resultsView.findViewById(R.id.btnBackToHome)

        // Načtení výsledků
        val results = loadQuizResults()

        // Dynamické zobrazení výsledků
        results.forEach { result ->
            val textView = TextView(this)
            textView.text = result
            textView.setPadding(16, 8, 16, 8)
            textView.setTextColor(resources.getColor(android.R.color.white, theme))
            resultsList.addView(textView)
        }

        // Návrat na úvodní stránku
        btnBackToHome.setOnClickListener {
            showHomePage()
        }

        replaceView(resultsView)
    }
```
Vytvoříme si soubor `results.xml` pro zobrazení stránky s výsledky kvízu
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    android:background="@drawable/background">

    <TextView
        android:id="@+id/resultsTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Historie výsledků"
        android:textSize="24sp"
        android:textColor="@android:color/white"
        android:layout_gravity="center"
        android:layout_marginTop="120sp"
        android:layout_marginBottom="16dp" />

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <LinearLayout
            android:id="@+id/resultsList"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical" />
    </ScrollView>

    <Button
        android:id="@+id/btnBackToHome"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Zpět na úvodní stránku"
        android:layout_gravity="center"
        android:layout_marginTop="16dp" />
</LinearLayout>
```
### Nyní si už pouze přidáme metody do `showHomepPage`, aby se nám zobrazovali a spouštěli všechny funkce, které jsme si vytvořili
Zde je kompletní kód `MainActivity.kt`
```
package com.example.myapp016a_christmasapp

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.widget.Button
import android.widget.FrameLayout
import android.widget.LinearLayout
import android.widget.RadioButton
import android.widget.RadioGroup
import android.widget.TextView
import android.widget.Toast
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity
import com.example.myapp016a_christmasapp.databinding.ActivityMainBinding
import java.text.SimpleDateFormat
import java.util.*

class MainActivity : AppCompatActivity() {

    private lateinit var container: View
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Inicializace binding
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        container = binding.container
        showHomePage()
    }

    //Otázky pro kvíz
    private val questions = listOf(
        Question("Kde se tradičně pečou perníčky?", listOf("V troubě", "Na grilu", "V mikrovlnce"), 0),
        Question("Jakou barvu má Santa Clausův oblek?", listOf("Modrou", "Červenou", "Zelenou"), 1),
        Question("Kdy slavíme Štědrý den?", listOf("24. prosince", "25. prosince", "31. prosince"), 0),
        Question("Kdo tradičně nosí dárky v České republice?", listOf("Ježíšek", "Santa Claus", "Děda Mráz"), 0),
        Question("Který den se tradičně zdobí vánoční stromeček v Česku?", listOf("24. prosince", "6. prosince", "1. prosince"), 0),
        Question("Jaký druh ryby je tradičně servírován na Štědrý den?", listOf("Treska", "Kapr", "Losos"), 1),
        Question("Co se tradičně lije během českých Vánoc pro věštění budoucnosti?", listOf("Vosk", "Olovo", "Zlatý písek"), 1)
    )

    // Indexy otázek a správně odpovědi
    private var currentQuestionIndex = 0
    private var correctAnswers = 0

    //Homepage (nemáme jako activity_main)
    private fun showHomePage() {
        val inflater = LayoutInflater.from(this)
        val homeView = inflater.inflate(R.layout.homepage, null)
        val countdownTimer: TextView = homeView.findViewById(R.id.countdownTimer)
        val randomWish: TextView = homeView.findViewById(R.id.randomWish)
        val btnNextWish: Button = homeView.findViewById(R.id.btnNextWish)
        val btnQuiz: Button = homeView.findViewById(R.id.btnQuiz)
        val btnViewResults: Button = homeView.findViewById(R.id.btnViewResults)

        // Odpočet
        startCountdown(countdownTimer)

        // Náhodné přání
        randomWish.text = getRandomWish()

        //Další přání
        btnNextWish.setOnClickListener {
            randomWish.text = getRandomWish()
        }

        // Přechod na kvíz
        btnQuiz.setOnClickListener {
            showQuizPage()
        }

        // Přechod na zobrazení výsledků
        btnViewResults.setOnClickListener {
            showResultsPage()
        }


        replaceView(homeView)
    }

    //Start kvízu
    private fun showQuizPage() {
        val inflater = LayoutInflater.from(this)
        val quizView = inflater.inflate(R.layout.fragment_quiz, null)

        val questionText: TextView = quizView.findViewById(R.id.questionText)
        val answersGroup: RadioGroup = quizView.findViewById(R.id.answersGroup)
        val btnNext: Button = quizView.findViewById(R.id.btnNext)

        setupQuestion(questionText, answersGroup)

        btnNext.setOnClickListener {
            val selectedOption = answersGroup.checkedRadioButtonId
            if (selectedOption == -1) {
                Toast.makeText(this, "Vyberte odpověď", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            if (selectedOption == questions[currentQuestionIndex].correctAnswer) {
                correctAnswers++
            }

            currentQuestionIndex++
            if (currentQuestionIndex < questions.size) {
                setupQuestion(questionText, answersGroup)
            } else {
                showResultsDialog()
            }
        }

        replaceView(quizView)
    }

    //Výsledek kvízu
    private fun showResultsDialog() {
        saveQuizResult(correctAnswers, questions.size)

        val builder = AlertDialog.Builder(this)
        builder.setTitle("Výsledek kvízu")
        builder.setMessage("Správně jste odpověděli na $correctAnswers z ${questions.size} otázek.")

        builder.setPositiveButton("Hrát znovu") { _, _ ->
            currentQuestionIndex = 0
            correctAnswers = 0
            showQuizPage()
        }

        builder.setNegativeButton("Zpět na úvodní stránku") { _, _ ->
            showHomePage()
        }

        val dialog = builder.create()
        dialog.show()
    }

    //Nastavení otázky
    private fun setupQuestion(questionText: TextView, answersGroup: RadioGroup) {
        val question = questions[currentQuestionIndex]
        questionText.text = question.text
        answersGroup.removeAllViews()

        question.options.forEachIndexed { index, option ->
            val radioButton = RadioButton(this)
            radioButton.text = option
            radioButton.id = index

            // Změna barvy textu
            radioButton.setTextColor(resources.getColor(android.R.color.white, theme))

            answersGroup.addView(radioButton)
        }
    }

    // Konfigurace preferencí
    private val PREFS_NAME = "quiz_results_prefs"
    private val RESULTS_KEY = "quiz_results"

    // Uložení výsledků
    private fun saveQuizResult(correct: Int, total: Int) {
        val sharedPreferences = getSharedPreferences(PREFS_NAME, MODE_PRIVATE)
        val results = sharedPreferences.getStringSet(RESULTS_KEY, mutableSetOf())?.toMutableSet() ?: mutableSetOf()

        // Formátování data s českou lokalizací
        val dateFormat = SimpleDateFormat("d. MMMM yyyy", Locale("cs", "CZ"))
        val currentDate = dateFormat.format(Date())

        // Formátovaný výsledek
        val newResult = "Správně: $correct z $total (dokončeno $currentDate)"
        results.add(newResult)

        sharedPreferences.edit().putStringSet(RESULTS_KEY, results).apply()
    }

    // Načtení výsledků
    private fun loadQuizResults(): List<String> {
        val sharedPreferences = getSharedPreferences(PREFS_NAME, MODE_PRIVATE)
        return sharedPreferences.getStringSet(RESULTS_KEY, emptySet())?.toList() ?: emptyList()
    }

    // Zobrazení výsledků
    private fun showResultsPage() {
        val inflater = LayoutInflater.from(this)
        val resultsView = inflater.inflate(R.layout.results, null)

        val resultsList: LinearLayout = resultsView.findViewById(R.id.resultsList)
        val btnBackToHome: Button = resultsView.findViewById(R.id.btnBackToHome)

        // Načtení výsledků
        val results = loadQuizResults()

        // Dynamické zobrazení výsledků
        results.forEach { result ->
            val textView = TextView(this)
            textView.text = result
            textView.setPadding(16, 8, 16, 8)
            textView.setTextColor(resources.getColor(android.R.color.white, theme))
            resultsList.addView(textView)
        }

        // Návrat na úvodní stránku
        btnBackToHome.setOnClickListener {
            showHomePage()
        }

        replaceView(resultsView)
    }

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

    //Získání náhodného přání
    private fun getRandomWish(): String {
        val wishes = listOf(
            "Veselé Vánoce a šťastný nový rok!",
            "Přejeme klidné a pohodové Vánoce!",
            "Užijte si svátky plné radosti a lásky!",
            "Šťastné a veselé Vánoce přejeme!"
        )
        return wishes.random()
    }

    // Nahrazení zobrazeného layoutu
    private fun replaceView(newView: View) {
        val container = findViewById<FrameLayout>(R.id.container)
        container.removeAllViews()
        container.addView(newView)
    }

    data class Question(val text: String, val options: List<String>, val correctAnswer: Int)
}

```
## Nyní nám aplikace funguje a my si můžeme užít svátky klidu a pohody 🎄