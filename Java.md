Un programma Java è organizzato come un insieme di **classi**.

Una classe contiene dichiarazioni di variabili (**attributi**) e di funzioni (**metodi**)
* valore degli attributi caratterizano le singole istanze (*oggetti*) di una classe
* metodi servono per manipolare le istanze

Il programma principale è rappresentato da metodo speciale di una classe: **main**.

#### Primo programma Java

```java
public class HelloWorld{
	public static void main(String[] args){
		System.out.println("Hello world!");
	}
}
```

#### Esempio di classe in Java

```java
public class Data{
	private int giorno;
	private int mese;
	private int anno;
	
	// restituisce giorno
	public int leggiGiorno(){...}
	
	// restituisce mese
	public int leggiMese(){...}
	
	// restituisce anno
	public int leggiAnno(){...}
}
```
	NOTA! per convenzione utilizzare lower Camel case per variabili e metodi:
	prima parola minuscola, susseguenti maiuscole, senza spazi.
	(es. leggiGiorno).


### Class

Una **classe** può essere vista come tipo definito da utente che specifica operazioni utilizzabili su tipo stesso.

Tipo può essere usato per dichiarare altre variabili:

```java
int a, b;
// dichiara due variabili a,b su quali è possibile fare tutte operazioni predefinite per tipo int

Data d
// dichiara una variabile d su quale è possibile fare tutte operazioni definite in classe Data
```

Possiamo dire che classe definisce un *tipo di dato astratto*.

### Oggetti

Tutti oggetti della stessa classe hanno **stessa struttura** (il numero e tipo di attributi è lo stesso).

***es.*** classe Data definisce tutte date possibili tramite attributi *giorno*, *mese*, *anno*

Ogni oggetto è caratterizzato da uno **stato** dato da valore degli attributi dell'oggetto.

***es.*** stato dell'oggetto "*oggi*" definito da valore degli attributi *giorno*, *mese*, *anno* corrispondenti alla data di oggi

### Accesso ad attributi/metodi

"**notazione punto**"

```java
Data d;
int x;
//codice che inizializza d
x = d.leggiGiorno();
```
* invochiamo il metodo **leggiGiorno()** su oggetto **d**
	(restituisce valore del giorno di Data **d**)

* si dice anche che a oggetto **d** inviamo il *messaggio* **leggiGiorno**

### Cambiamento di stato

Stato di oggetti può cambiare attraverso invocazione di metodi opportuni.

Esistono alcuni casi in cui oggetti sono ***immutabili*** (non possono essere modificati).
***es.*** classe predefinita *String*

#### Metodo *giornoDopo()*

Per modificare stato, metodo deve poter accedere a campi dell'oggetto su cui è stato chiamato.

Nella definizione di un metodo ci si può diferire direttamente (senza *notazione punto*) ad attributi e metodi dell'oggetto:
```java
public void giornoDopo(){
	giorno++
	
	if (giorno > 31) {
		giorno = 1
		mese++;
	}
	if (mese > 12) {
		mese = 1
		anno++;
	}
}
```

### Private vs. Public

Attraverso metodi ***public*** di una classe è possibile vedere stato di un oggetto:
```java
Data d;
int x;

x = d.leggiGiorno()
```

MA non posso accedere direttamente a dati ***private***:
```java
if(d.mese == 12){...}
// ERRORE DI COMPILAZIONE!
```

### Tipi primitivi e variabili

##### Tipi Numerici
* **byte**: 8 bit
* **short**: 16 bit
* **int**: 32 bit
* **long**: 64 bit
* **float**: 32 bit
	decimal values with approx. 7 significant digits
* **double**: 64 bit
	decimal values with approx. 16 significant digits
##### Altri tipi
* **boolean**: true, false
* **char**: 16bit, Unicode
##### Dichiarazione
```java
byte unByte;

int a, b=3, c:

char c='h', car;

boolean trovato=false;
```

##### Default values

| type                      | default value |
| ------------------------- | ------------- |
| byte                      | 0             |
| short                     | 0             |
| int                       | 0             |
| long                      | 0L            |
| float                     | 0.0f          |
| double                    | 0.0d          |
| char                      | \u0000'       |
| String<br>(or any object) | null          |
| boolean                   | false         |

### Tipi riferimento

Variabili di tipo **primitivo** (numerico, char, bool) contengono *direttamente* il valore.

Tutte altre contengono *riferimenti* a valori:
* tipi definiti da utente (classi, interfacce)
* array, enumerazioni

Ogni variabile dichiarata da una classe contiene un riferimento ad un oggetto:
* *indirizzo di memoria*
* valore effettivo dell'indirizzo non è accessibile al programmatore (e non interessa!)

Un oggetto è memorizzato in un'opportuna area di memoria.
***es.*** **d** di tipo **Data** contiene indirizzo della *prima cella dell'oggetto*

#### Variabili vs Tipi riferimento

Tipi riferimento e primitivi possono essere utilizzati in maniera intercambiabile:
* dichiarazioni di variabili e parametri
* tipo del valore restituito da un metodo
* . . .

Tuttavia le variabili:
* consentono di accedere agli oggetti
* sono *allocate nello stack* quando viene eseguito il metodo dove sono dichiarate
* oggetti referenziati dalle variabili sono *allocati su heap*
* le variabili sono *deallocate **quando il metodo termina***

#### Dichiarazione ed inizializzazione

Dichiarazione di una variabile di tipo riferimento **non** alloca spazio per un oggetto, solo per un *riferimento* ad un oggetto.

A una variabile di tipo riferimento è assegnato inizialmente il riferimento *null* per indicare che variabile non è ancora associata ad alcun oggetto.

***es.*** **Data d**
**d** vale *null*, non esiste ancora un oggetto di tipo **Data**

Parametro / variabile locale non possono essere usati senza essere inizializzati:
	compilatore rileva staticamente mancanza di inizializzazione
In entrambi i casi occore *costruire* un oggetto ed *inizializzarlo esplicitamente*.


### New

Costruzione di un oggetto realizzato *dinamicamente* tramite operatore **new**:

```java
Data d = new Data();
```

* costruisce un nuovo oggetto di tipo **Data**
* restituisce il riferimento all'oggetto appena creato
	il riferimento viene conservato nella variabile d per poter usare oggetto
* **Data()** è metodo particolare chiamato costruttore
	ha stesso nome della classe, si riconosce come metodo da parentesi ()

#### Dichiarazione e creazione

```java
Data data;

data = new Data();

data = new Data();
// riferimento a primo oggetto Data è perso
// non c'è più modo di accedere a oggetto
// oggetto verrà distrutto da garbage collector
```

### Costruttori

Se non si definisce costruttore, compilatore fornisce **costruttore di default** (senza parametri) che:
* alloca spazio per attributi di tipo primitivo
* alloca spazio per riferimenti ad attributi di tipo definito da utente
* inizializza a *null* tutti i riferimenti, a *0* tutte variabili numeriche, a *false* tutti i boolean

Se dev fornisce costruttori personalizzati, il compilatore **non** fornisce quello di default.

#### es. Costruttori di default

```java
public class C {
	private int i1;
	private int i2;
}

public class Esempio {
	public static void main(String[] args){
		C x;
		x = new C();
		// corretto, non c'è costruttore personalizzato, compilatore fornisce costruttore default senza parametri
		x = new C(5,7);
		// ERRORE DI COMPILAZIONE, non c'è costruttore personalizzato che prende due parametri
	}
}
```

#### es. Costruttori personalizzati

```java
public class C{
	private int i1;
	private int i2;
	
	public C(int a1, int a2){
		i1 = a1;
		i2 = a2;
	}
	public C(int a){
		i1 = a;
		i2 = a;
	}
}

public class Esempio {
	public static void main(String[] args){
		C x, y, z;
		
		x = new C(1);
		// corretto
		y = new C(1,4);
		// corretto
		z = new C();
		// ERRORE DI COMPILAZIONE, avendo fornito costruttori personalizzati il compilatore non fornisce costruttore di default
	}
}
```

#### Esempio di costruttore

```java
public Data(int g, int m, int a){
	giorno = g;
	mese = m;
	anno = a;
}

Data d = new Data(20,3,2007)
```
* crea un oggetto **d** di tipo **Data** e lo inizializza al *20/03/2007*
	**NOTA!** implementazione più sofisticata controllerebbe che data proposta sia legale, rifiutando 31/02/2007


#### Inizializzazione ed accesso

```java
public class Persona {
	private String nome;
	private Persona padre;
	private int eta;
	public Persona(String n){
		nome = n;
		padre = null;
		eta = 0;
	}
	public void setPadre(Persona p){
		padre = p;
	}
	public void setEta(int e){
		eta = e;
	}
}

public class Esempio{
	public static void main(String[] args){
		Persona paolo, pietro;
		
		int i = 20;
		paolo = new Persona("Paolo");
		paolo.setEta(i)
		
		i = 30; // età paolo rimane 20
		pietro = new Persona("Pietro");
		pietro.setEta(i);
		paolo.setPadre(pietro); //paolo.padre.eta = 30
		pietro.setEta(i+1); //paolo.padre.eta = 31
	}
}
```

### Creazione e distruzione

Se implementazione deve essere *private*, unico modo per inizializzare un oggetto è specificare uno o più costruttori.
	**NOTA!** creazione oggetto comporta sempre invocazione di un costruttore

Costruttore svolge due operazioni:
* allocazione memoria necessaria a contenere oggetto
* inizializzazione di spazio allocato, assegnando valori opportuni

In Java non è necessario deallocare esplicitamente oggetti: il **garbage collector** è una routine di sistema che provvede a liberare memoria quando serve (o meglio quando *non serve più*).

### Condivisione (*Sharing*/*Aliasing*)

Un oggetto è **condiviso** tra due variabili se *entrambe accedono ad esso*.

Assegnamento di variabili di tipo riferimento **genera condivisione**.

Se oggetti condivisi sono modificabili, modifiche apportate attraverso una variabile *sono visibili anche attraverso altra*.

```java
Data d1, d2;

d2 = d1;
d2.giornoDopo();

System.out.println(d1.getGiorno());
// stampa la data di d1 avendo invocato giornoDopo() tramite d2
```


### Allocazione stack vs. heap

Quando un metodo termina, tutte variabili del corrispondente record di attivazione sono distrutte, però oggetti su heap **non** sono necessariamente distrutti.

```java
public Data foo(){
	Data d = new Data(1,1,2005);
	return d;
}

public static void main(String[] args){
	Data x = foo();
}
```

Riferimento **d** esiste solo su stack durante esecuzione di **foo()** , viene deallocato quando **foo()** termina:
* oggetto costruito *continua a vivere su heap!*
* garbage collector non pulisce memoria perchè **x** *continua ad avere un riferimento* ad oggetto su heap.

### Tipi array

Dato un tipo **T** (predefinito / definito da utente) un **array** di **T** è definito come
```java
T[]
```

Similmente sono dichiarati gli **array *multidimensionali***
```java
T[][]
T[][][]
```

***es.***
```java
int[]
float[]
Persona[]
```

#### Dichiarazione ed inizializzazione

##### Dichiarazione
```java
int[] ai1, ai2;
float[] af1;
double ad[];
Persona[][] ap;
```

##### Inizializzazione
```java
int[] ai = {1,2,3};
double[][] ad = {{1.2,2.5},{1.0,1.5}}
```

In macanza di inizializzazione, dichiarazione di array non alloca spazio per elementi dell'array.

Allocazione si realizza dinamicamente tramite operatore:
```java
new <tipo> [<dimensione>]
```

```java
int[] i = new int [10]
i = {10, 11, 12}

float[][] f = new float[10][10]

Persona[] p = new Persona[30]
```

Se gli elementi non sono di un tipo primitivo, operatore **new** alloca *solo spazio per i riferimenti*.

#### Definizione array di oggetti

```java

Persona[] person;
// definita solo variabile person, array non esiste
person = new Persona[20]
//array è stato creato, diversi oggetti di tipo Persona non esistono
person[0] = new Persona();
//un oggetto di tipo Persona è stato creato e riferimento a oggetto inserito in posizione 0
```

#### Array di oggetti vs. Array di tipi base

Istruzione `float[] f = new float[10]` crea un oggetto di tipo array di float e alloca spazio per 10 float.

Istruzione `Persona[] p = new Persona[10]` crea un oggetto di tipo array di **Persona** e alloca spazio per 10 riferimenti ad oggetti tipo **Persona**.
(*non viene allocato spazio per oggetti veri e propri!*)

#### Iterare negli array

```java
int sum(int[] a){
	int result = 0;
	for (in n : a) // "for each n in a"
		result += n;
	return result;
}
```
la variabile **n** indica il *generico elemento* di array, non indice!

```java
int sumEta(Persona[] a){
	int result = 0;
	for (Persona in p : a)
		result += p.getEta();
	return result
}
```

### Chiamata di metodi

* Vengono valutati parametri attuali

* Viene creato **record di attivazione** sullo stack
	* spazio per *parametri formali*
	* spazio per *variabili locali*

* Esecuzione del corpo

* Regola per il passaggio parametri:
	* parametri cui tipo è uno dei tipi semplici -> passati per copia
	* parametri cui tipo è tipo riferimento -> passati per riferimento

#### Passaggio parametri e reference

```java
public class Data{
	private int giorno;
	private int mese;
	private int anno;
	
	public void copiaIn(Data d){
		d.giorno = giorno;
		d.mese = mese;
		d.anno = anno;
	}
	
	public static void main(String[] args){
		Data d1 = new Data(3,2,1984);
		Data d2 = new Data(1,1,1990);
		d1.copiaIn(d2);
	}
}
```

#### Visibilità nomi

Variabili locali ad un metodo (o parametri formali) possono *mascherare* attributi della classe.

Soluzione:
* pseudo-variabile **this** contiene riferimento ad oggetto corrente
* può essere utilizzata per aggirare mascheramenti


#### Aggirare mascheramenti

```java
public class Automobile{
	private String colore, marca, modello;
	
	public void trasforma(String marca, String modello){
		this.marca = marca;
		this.modello = modello;
	}
	
	public static void main(String[] args){
		Automobile a = new Automobile();
		
		a.trasforma("Ford","T4");
		//in trasforma this ci consente di modificare i valori degli attributi di a dato che hanno lo stesso riferimento
	}
}
```

altro esempio:
```java
public class Data{
	private int giorno;
	private int mese;
	private int anno;
	
	public void giornoDopo(){
		this.giorno++;
		
		if (this.giorno > 31){
			this.giorno = 1;
			this.mese++;
		}
		
		if (this.mese >12){
			this mese = 1;
			this.anno++;
		}
	}
	
	public static void main(String[] args){
		Data d1 = new Data();
		Data d2 = new Data();
		d1.giornoDopo(); //in giornoDopo this è stesso riferimento di d1
		d2.giornoDopo();  //in giornoDopo this è stesso riferimento di d2
	}
}
```

#### Restituire un riferimento

Pseudo-variabile **this** può essere utilizzata per restituire un riferimento all'oggetto corrente.

```java
public class InsiemeDiInteri{

	...
	
	public InsiemeDiInteri inserisci(int i){
		
		// imagine che metodo modifichi this inserendo elemento i
	
		return this; // restituisce insieme modificato
	}
}

InsiemeDiInteri x,y,z;

// imagine inizializzazione opportuna di x, y

z = (x.inserisci(2)).unione(y)
```

### Metodi e attributi di classe

*Sintassi*: `static <definizione dell'attributo / metodo`

Un attributo di classe è *condiviso da tutti oggetti* della classe.

Si può accedere ad attibuto di classe (**se public**) senza bisogno di cleare oggetto tramite *dot notation*:
* `<nome classe>.<nome attributo>`

Un metodo di classe può essere invocato senza bisogno di creare un oggetto tramite *dot notation*:
* `<nome classe>.<nome metodo>(<par.attuali>)`
	* *es.* `Calculator.sum(5,3)`
* nome di classe può essere omesso se non ci sono problemi di ambiguità
##### Vincoli

Un metodo ***static*** può accedere *solamente* ad attributi e metodi ***static***.

Un metodo convenzionale può accedere liberamente a metodi ed attributi ***static***.


```java
public class Shape{

	// STATIC VARIABLE: there is only ONE shared "screen" variable for entire class belonging to class Shape itself, not individual objects.
	// all Shape objects will "share" the screen variable
	static Screen screen = new Screen(); // inizializzazione
	
	// STATIC METHOD: belongs to Shape class itself, can be called using Shape.setScreen()
	// receives a Screen object 's' as parameter and assignts it to shared static variable 'screen'
	static void setScreen(Screen s){
		screen = s;
		}
	
	// NORMAL METHOD: belongs to an instance/object of Shape.
	// calls the static method setScreen() with the Screen object s received as parameter
	void show(Screen s){
		setScreen(s);
		}
	
	public static void main(String[] args){
		
		// setScreen() is static, we can call through class name	
		Shape.setScreen(new Screen()); 
		// a new Screen object is created and passed as argument, which changes the reference of the static variable
			
		Shape.show(new Screen()); // ERROR
		// show() is normal method, can't be called through class name
		
		// create two different Shape objects 's1' and 's2'
		// both belong to same class Shape
		// do NOT create new Screen, as it is already initialized and belongs TO the class Shape
		Shape s1 = new Shape(), s2 = new Shape();
		
		// create Screen object 's'
		Screen s = new Screen();
		// at this point the static variable screen still references the Screen object passed at the beginning of main
		
		// 
		s1.setScreen(s);
		// this is correct, we CAN call a static method using object reference (s1.)
		// the reference of static variable screen changes again and references the new Screen object 's'
		// therefore s2.screen == s1.screen == s because both objects see the SAME static variable belonging to and shared by the entire class
	}
}
```

Possiamo invocare un costruttore dall'interno di un altro tramite la notazione
* `this(<elenco parametri attuali>)
* **this** *deve* essere la prima istruzione

```java
import java.util.Calendar;

// CONTRUCTOR 1 (takes 3 arguments)
public Data(int g, int m, int a){

	// check whether the date is valid
	//dataValida is a static method
	// can be called wihtout creating Data object
	if(dataValida(g,m,a)){
		// if the date is valid, initialize the instance variables
		giorno = g;
		mese = m;
		anno = a;
	}
	else ...
	// if date not valid use alternative logic
	// ex. throw exception
}

// CONSTRUCTOR 2 (takes 2 arguments)
public Data(int g, int m){
	
	this(g,m,1990)
	// call CONSTRUCTOR 1 of the same class
	// passing 'g','m' and a default year set to 1900
	// equivalent to new Data(g,m,1990) but initializing CURRENT object rather than creating separate Data object
}
```

**this()** := "*call another constructor belonging to the same class passing these arguments*"

Known as **constructor chaining**, allows us to duplicate (in this case) the validation and initialization logic.

### Attributi costanti

Possibile definire attributi costanti tramite notazione
`final <definizione di attributo> = <valore>`

```java
public class Automobile{
	int colore; // instance variable: each Automobile object has its own 'colore' variable
	
	final static int BLU = 0, GIALLO = 1;
	// static: BLU and GIALLO belong to the class, not individual objects
	// final: value CANNOT be changed after initialization
	
	// instance method: changes color of current Automobile object
	void dipingi(int colore){
		this.colore = colore;
		// assign parameter 'colore' value to object's instance variable 'this.colore'
	}
	
	public static void main(String[] args){
		Automobile a = new Automobile(); //new Automobile object
		
		a.BLU = 128; // ERROR, 'BLU' is final variable which cannot be changed after initialization
		
		System.out.println("BLU="+a.BLU); // correct
		// we can read value of 'BLU' (static)
		// we are (also) allowed to access value through object reference
	}
}
```


### Overloading metodi

All'interno di una classe possono esservi più metodi *con lo stesso nome* purchè si distinguano per **numero** e/o **tipo di parametri**.
	**NOTA!** il tipo di valore *restituito* **non basta** a distinguere due metodi

**Intestazione di un metodo** comprende il *numero*, *tipo*, *posizione dei parametri*.
**NON** include tipo di valore restituito.
	metodi overloaded **devono** avere *intestazioni diverse*!

Utile per definire funzioni con codice differente ma con effetti simili su tipi diversi.

```java
public class Prova{
	public int max(int a, int b, int c){
		...
	} // metodo 'max' #1
	
	public double max(double a, double b){
		...
	} // metodo 'max' #2
	
	public int max(int a, int b){
		...
	} // metodo 'max' #3
}

public static void main(String[] args){
	Prova p = new Prova();
	
	p.max(2, 3, 5); // chiama metodo 'max' #1
	p.max(2.3, 3.14); // chiama metodo 'max' #2
	p.max(2,3); // chiama metodo 'max' #3
}
```

### Reference e operatore `==`

Operatore di confronto `==` confronta valori dei riferimenti (*identità*) e non gli oggetti (*stato*).

```java
Data d1 = new Data(1,12,2001);
Data d2 = new Data(1,12,2001);

if (d1==d2){ // FALSO, riferimenti diversi anche se stato oggetti è stesso
	...
} 

d1 = d2; 
// confronto d1 == d2 diventa vero
// abbiamo creato un ALIAS: riferimenti sono uguali
```

### Confronto di uguaglianza

Metodo **equals()** confronta se due oggetti hanno **stesso valore dello stato**.
	**NOTA!** per `String` confronta se contengono *stessa sequenza di caratteri*

Ci dice se due oggetti sono **equivalenti**.
	significato di ciò *dipende dal tipo dell'oggetto*

```java
String a = "Luciano"
String b = "Giovanni"
a.equals(b); // FALSE

String c = new String("Ciao");
String d = new String("Ciao");
if(c.equals(d)); //TRUE
```

### String

Stringhe sono **immutabili**.
	non si possono aggiungere/togliere caratteri a stringa, bisogna costruire nuova stringa.

**Costruttori**:
* `String()`
	creates empty string `""`
* `String(String s)`

Operatore di concatenamento: **+**

Alcuni metodi pubblici:
* `int length()` restituisce lunghezza stringa
* `char charAt(int index)` restituisce il char alla posizione **index**
	(primo charattere ha posizione 0)
* `String substring(int beginIndex)` restituisce una parte della stringa partendo da posizione **beginIndex** fino a fine stringa

```java
public class ProvaString{
	public static void main(String[] args){
	
		String a = new String(); // 'a' ref a stringa vuota
		
		String b = new String("Ciao"); // 'b' ref a stringa "Ciao"
		// equivalente (abbreviazione): String b = "Ciao"
		
		String c = new String(b); // 'c' è copia di 'b'
		// stato uguale (valore), identità diversa (ref)
		
		String d = b; // 'd' è alias di 'b'
		
		System.out.println(b + " " + c + " " + d);
	}
}
```

Assegnamento `String d = b` è un assegnamento dei **riferimenti**.
	non si copia l'oggetto


### Enumerazioni

Una **classe enumerata** (***enum***) è un tipo speciale di classe che permette di definire un insieme di valori **costanti** e **predefiniti**.

Dunque ci permette di modellare insiemi con **cardinalità ridotta**.

```java
enum Size{
	SMALL, MEDIUM, LARGE, X_LARGE
};

Size s = Size.MEDIUM;
```

Dunque **Size** è una vera classe che ha esattamente quattro istanze
- non c'è bisogno di costruire altre
- non c'è bisogno di usare **equals** per confrontare i valori, basta `==`
- **s** può essere solo **null** o uno dei valori enumerati
	Non possiamo assegnare un valore non enumerato dalla classe. 
	***es.*** :
```java
enum Giorno{
	LUNEDI,
	MARTEDI,
	MERCOLEDI,
	GIOVEDI,
	VENERDI,
	SABATO,
	DOMENICA
}

Giorno oggi = Giorno.LUNEDI;

Giorno oggi = "Natale"; // ERROR
```



Ad una classe enumerata si possono aggiungere costruttore, metodi e attributi.

```java
public enum Size{
	
	SMALL("S"), MEDIUM("M"), LARGE("L"), X_LARGE("XL");
	// each possible value has an associated abbreviation that is passed to the enum constructor as argument
	
	private String abbreviation; // private instance variable
	
	private Size(String abbreviation){
		this.abbreviation = abbreviation;
		// receives abbreviation String and assigns it to 'abbreviation' instance variable
	}
	
	public String getAbbreviation(){
		return abbreviation; // public method
	}
}
```
- permettono di associare qualsiasi informazione alle costanti enumerate
- costruttori invocati solo quando vengono "costruite" le costanti
	- **NOTA!** non possiamo costruire oggetti generici da classi enumerazioni

Tutte classi enumerate offrono i seguenti metodi:
- `static Enum valueOf(Enumtype.class, String name)` 
	restituisce costante enumerata dalla classe indicata che ha quel nome
- `String toString()`
	restituisce il nome della costante enumerata
- `Size[] valori = Size.values();`
	restituisce un array contenente tutti i valori della classe

```java
import java.util.Scanner; // scanner class to read input from keyboard

public class ProvaString{
	public static void main(String[] args){
		Scanner in = new Scanner(System.in); // create scanner object
		String str = in.next(); //read a String entered by user
		
		Size size = Enum.valueOf(Size.class, str);
		// convert String into corresponting Size enum constant
		
		System.out.println(size.toString());
		// print name of selected enum constant
	}
}
```

- `name()`
	restituisce nome della costante enumerativa
- `ordinal()`
	restituisce posizione (*partendo da 0*)
- `compareTo()`
	confronta oggetto corrente **C** con variabile enumerativa passata come parametro e restituisce
	* valore negativo se **C** è minore del parametro
	* zero se **C** è uguale al parametro
	* valore positivo se **C** è maggiore del parametro

#### Loop generalizzato

```java
enum Color{RED,WHITE,BLUE}

for(Color c : Color.values()){
	...
}
```

#### Esempio ricco
```java
public enum Planet{
	MERCURY (3.303e+23, 2.4397e6), VENUS (4.869e+24, 6.0518e6),
	EARTH (5.976e+24, 6.37814e6), MARS (6.421e+23, 3.3972e6),
	JUPITER (1.9e+27, 7.1492e7), SATURN (5.688e+26, 6.0268e7),
	URANUS (8.686e+25, 2.5559e7), NEPTUNE (1.024e+26, 2.4746e7),
	PLUTO (1.27e+22, 1.137e6);
	
	private final double mass; // in kgs
	private final double radius; // in meters
	
	Planet(double mass, double radius){ //constructor
		this.mass = mass; this.radius = radius;
	}
	
	public double mass(){
		return mass;
	}
	
	public double radius(){
		return radius;
	}
	// universal gravitational constant (m^3 kg^-1 s^-2)
	public static final double G = 6.67300E-11;
	
	public double surfaceGravity(){
		return G * mass / (radius * radius);
	}
	
	public double surfaceWeight(double otherMass){
		return otherMass*surfaceGravity();
	}
}
```