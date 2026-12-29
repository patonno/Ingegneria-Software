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


## Classi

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

***es.*** classe **Data** definisce tutte date possibili tramite attributi *giorno*, *mese*, *anno*

Ogni oggetto è caratterizzato da uno **stato** dato da valore degli attributi dell'oggetto.

***es.*** stato dell'oggetto "*oggi*" definito da valore degli attributi *giorno*, *mese*, *anno* corrispondenti alla data di oggi

### Accesso ad attributi/metodi

"**notazione punto**"

```java
Data d;
int x;
// codice che inizializza d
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

```java
// a partire da peso di un corpo su pianeta Terra, calcolare e stampare peso su tutti altri pianeti

public static void main(String[] args){

	// convert the first command-line argument into a double
	// probably contains weight on earth entered by user
	double earthWeight = Double.parseDouble(args[0]);
// IMPORTANT NOTE: args[0] is not read from keyboard using Scanner, it is passed on program launch from CLI
	
	double mass = earthWeight / EARTH.surfaceGravity();
	
	for (Planet p : Planet.values())
		System.out.printf("Your weight on %s is %f\n",
		p, p.surfaceWeight(mass));
}
```

### Tipi riferimento per tipi primitivi (*Wrapper class*)

Tipi primitivi possono essere usati come riferimento per omogeneità.

Java fornisce classi predefinite:
- Integer
- Character
- Float
- Long
- Short
- Double
	sono in *java.lang*

Un oggetto **Integer** contiene un **int** ma viene inizializzato solo con i costruttori.
	il tipo **Integer** è *immutabile*!

***es.***
```java
Integer i; 
// qui 'i' vale null, non è stato assegnato un ref

i = new Integer(5); 
// 'i' è un ref a oggetto Integer che contiene 5
	// vecchia sintassi, ora si scriverebbe in Java moderno:
	i = Integer.valueOf(5)
	//oppure 
	Integer i = 5


Integer x = i; // SHARING: 'x' e 'i' ref stesso oggetto
	// non crea un nuovo oggetto Integer

int y = x.intValue();
// convertire oggetto Integer 'x' in tipo primitivo int 'y'
// 'y' ha valore 5, non è un ref

i = y; // BOXING AUTOMATICO (autoboxing)
	// assegnamo un int primitivo ad un Integer, conversione automatica
	// equivalente a:
	i = Integer.valueOf(y);

y = i; // UNBOXING AUTOMATICO (auto-unboxing)
	// assegnamo un Integer ad un int primitivo, estrazione automatica
	// equivalente a:
	y = i.intValue();


i = 3; // come visto sopra
	
// NOTA! per tutte le qui viste operazioni di assegnazione di referenza (includo autoboxing/unboxing), 'i' deve essere almeno stato dichiarato con:
	Integer i;
```

### Catene puntate

Un oggetto può avere attributi che sono a loro volta oggetti/metodi che restituiscono oggetti.

Accesso a metodi ed attributi avviene a *catena*.

***es.***
```java
System.out.println();
```
- **out** è attributo *pubblico statico* di classe **System**
- classe di **out** *fornisce metodo **println()***

```java
String b = new String("Ciao"); // new String object

String a = b.substring(1).substring(2)
//extract substring starting at index 1 from 'b', then extract substring starting at index 2 FROM RESULT of first substring

System.out.println(a);
```

Operatore `.` è **associativo a sinistra**.

	`(b.substring(1)).substring(2)`

	`(System.out).println()`



## Ereditarietà

Possibile stabilire una relazione "*sottoclasse di*" ($\subseteq$) fra classi di un programma Java.
	una relazione d'ordine parziale (riflessiva + transitiva)

```java
public class B extends A {
	...
}
```

- **A** classe base (***antenato***, ***padre***, ***superclasse***, ...)
- **B** classe derivata (***discendente***, ***figlio***, ***erede***, ***sottoclasse***, ...)

Sottoclasse **eredita tutta implementazione** (attributi e metodi) della superclasse.
	Attributi/metodi della superclasse sono *implicitamente definiti* anche nella sottoclasse (con alcune differenze)

Sottoclasse può *aggiungere* nuovi attributi e metodi.

Sottoclasse può *ridefinire* metodi delle sue superclassi.
	lasciando **invariato** numero e tipo dei parametri
	detto "**overriding**"

```java
public class Automobile{
	private String modello;
	private boolean accesa;
	
	public Automobile(String modello){
		this.modello = modello;
		this.accesa = false;
	}
	
	public void accendi(){
		accesa = true;
	}
	
	public boolean puoPartire(){
		return accesa;
	}
}

public class AutomobileElettrica extends Automobile{
	
	// tutti attributi e metodi di superclasse 'Automobile' già definiti per sottoclasse 'AutomobileElettrica'
	// ha già variabili 'modello', 'accesa'
	// ha già metodi 'accendi', 'puoPartire'
	
	// aggiungiamo nuova variabile alla sottoclasse
	private boolean batterieCariche;
	
	// aggiungiamo nuovo metodo alla sottoclasse
	public void ricarica(){
		batterieCariche = true;
	}
}
```


### Overriding

Una sottoclasse può *ridefinire l'implementazione di un metodo*.
	*Intestazione* del metodo **non deve cambiare**.
	Intestazione **non include** il *tipo restituito*: 
		**Regola della covarianza**: il tipo di ritorno del metodo nella sottoclasse può essere *più specifico* (un **sottotipo**) rispetto al tipo di ritorno dichiarato nella superclasse.

```java
public class AutomobileElettrica extends Automobile{
	private boolean batterieCariche;
	
	public void ricarica(){
		batterieCariche = true;
	}
	
	@Override // non necessario ma consigliato
	public void accendi(){
		// NUOVA IMPLEMENTAZIONE:
			// metodo accensione auto elettrica diversa da auto ICE
	}
}
```

### Pseudo-variabile **super**

All'interno di un metodo della sottoclasse *posso riferire a metodi della superclasse*:
	`super.<nome metodo>(<lista par. attuali>)`

```java
public class AutomobileElettrica extends Automobile{
	private boolean batterieCariche;
	
	public void ricarica(){
		batterieCariche = true;
	}
	
	@Override
	public void accendi(){
		if(batterieCariche)
			super.accendi(); // usa 'accendi()' di superclasse
		else
			System.out.println("Batterie scariche");
	}
}
```


### Costruttori

Costruttori **non sono ereditati** perchè occorre *inizializzare anche nuovi attributi*.

Per inizializzare attributi private ereditati *richiamiamo costruttore della superclasse* tramite **super** all'interno del nuovo costruttore:
	`super(<lista par. attuali>)`
	come *prima istruzione* del costruttore.

Non chiamando esplicitamente costruttore della superclasse, compilatore *inserisce automaticamente invocazione* a costruttore *default* della superclasse.
	**NOTA!** potrebbe *non esistere* costruttore default

```java
public class AutomobileElettrica extends Automobile{

	...
	
	public AutomobileElettrica(String modello){
	
		super(modello); 
			// inizializza variabili private 'modello' e 'accesa'
			
		batterieCariche = false;
			// inizializza nuova variabile privata 'batterieCariche'
	}
}
```

### Object

In mancanza di indicazione differente, una classe Java *estende* la classe **Object**.

Classe **Object** fornisce alcuni metodi default:
- `public boolean equals(Object)`
	check whether two objects are *equal*
		by default checks memory references like `==`
		overridden by **String** class to compare content
- `public string toString();`
	converts an object into a String
		can be overridden
- `public int hashCode();`
	returns the *hash code* representing an object (used in data structures)



## Information Hiding

### Package

Classi ragruppate in **package**.
	definisce *regole di visibilità* per il gruppo di classi

Se una classe **C** è visibile nel package **pA** ma è dichiarata nel package **pB** viene denotata come **pB.C**
	***es.*** `import account.SavingsAccount;`
	si possono usare stessi nomi in package diversi senza generare confusione

#### Compilation unit

File `.java` che *contiene la dichiarazione* di una o più classi (o interfacce).
	una sola dichiarata pubblica (***public class***) avente stesso nome del file
		***es.*** `Student.java` contiene `public class Student`
		non può contenere *anche* `public class Teacher`

C'è *al più **un solo metodo main***.

Si può specificare package di appartenenza (stesso per tutte).
	non specificato si assume un package senza nome di default


Una **directory** contiene *una o più* **compilation unit**.

*Nuovo ambito di visibilità dei nomi*: 
	unit con stesso nome possono stare in package diversi.

Contiene un insieme di classi pubbliche ed un insieme di classi private al package 
	note come "*friendly*"

Classi pubbliche si possono **importare** in altri package. (*es. above*)

### Visibilità classi

**public** :
- *visibili a tutti* con **import** del package
- file *deve* avere stesso nome
- *massimo* una public class per file

**friendly** :
- *visibili solo all'interno* dello stesso package / compilation unit
- possono stare in un file con altre classi

***es.***
```java
// FILE 1
package myTools.text;
public class yyy{
	...
}
class Zzz{
	...
}
```

```java
// FILE 2
package myFigs.planar;
public class DrawableElement{
	...
}
class xxx{
	...
}
```

```java
// FILE 3
package myTools.text;
public class TextComponent{
	...
	Zzz z; // stesso package
	...
}
```

### Visibilità attributi e metodi

Attributi di una classe vengono sempre ereditati e possono essere:

- **public** :
	visibili a tutti

- **private** :
	visibili solo all'interno della classe
	non visibili nelle sottoclassi

- **protected** :
	visibili alle classi nello stesso package
	visibili alle sottoclassi

- **" friendly "** :
	visibili alle classi nello stesso package
	visibili solo alle sottoclassi nello stesso package

### Information Hiding

Una classe/attributo/metodo **public** è una *promessa agli utilizzatori* della classe.
	"*sarà disponibile e non cambierà*"
	**NOTA**! Molto vincolante

Tutte proprietà per cui vogliamo mantenere possibilità di modifica/eliminazione *devono essere **private***
	al massimo **friendly**

Fortemente consigliato che attributi di una classe **public** siano **private**/**friendly**
	usare metodi per accedervi

Metodi che possono essere usati da utilizzatori "esterni" della classe dovrebbero essere **public**
	attributi **friendly** usati solo quando classi all'interno dello stesso package devono avere *accesso privilegiato*
		es. classe **Lista** deve usare classe **Nodo** che implementa nodi della lista
		utile che **Lista** possa acedere ai campi di **Nodo**, ma utilizzatori di Lista NON devono poter accedere a **Nodo**

### Accesso membri private

Sottoclassi *non possono accedere* ad attributi/metodi **private** delle superclassi.

Sbagliato scrivere:
```java
public void accendi(){
	if (batterieCariche)
		accesa = true;
}
```
perchè **accesa** è private della superclasse.



## Polimorfismo

### Ereditarietà

Classe *definisce un **tipo***.

Sottoclasse *definisce un **sottotipo***.

Oggetto del sottotipo è *sostituibile* ad un oggetto del tipo.

Distinzione tra

- **tipo statico**: 
	tipo dichiarato

- **tipo dinamico**:
	tipo dell'oggetto attualmente asegnato

Java garantisce che sostitibilità *non comprometta* type safety.

Compilatore verifica che ogni oggetto venga manipolato correttamente in base al tipo statico.

Linguaggio garantisce che al run time non sorgano errori se si opera su oggetto cui tipo dinamico è un sottotipo del tipo statico.

```java
public class UsaAutomobile{
	public static void partenza(Automobile p){
		if (p.puoPartire())
			p.accendi();
	}
}

public static void main(String[] args){

	Automobile myCar = new AutomobileElettrica("T"); // LEGALE! (UPCASTING)
	// AutomobileElettrica è sottotipo di Automobile
	
	partenza(myCar);
	// 'partenza' ha static type 'Automobile', dynamic type 'AutomobileElettrica'
	// se 'AutomobileElettrica' avesse overridden 'puoPartire()'/'accendi()' eseguirebbe implementazione di sottoclasse
}
```

### Polimorfismo

**Polimorfismo** è capacità per un elemento sintattico di *riferirsi a elementi di diverso tipo*.

Variabile di tipo riferimento **T** può riferirsi ad un *qualsiasi oggetto* il cui tipo sia **T** o un *sottotipo di **T***.

Parametro formale di tipo riferimento **T** può riferirsi a *parametri attuali* cui tipo sia **T** o un sottotipo di **T**.

### Tipo statico vs. dinamico

**Tipo statico** definito dalla *dichiarazione*:
	`Automobile myCar;`

**Tipo dinamico** definito dal *costruttore* usato per definirlo:
	`AutomobileElettrica yourCar = new AutomobileElettrica();`

Tipo dinamico *può essere sottotipo* del tipo statico:
```java
Automobile myCar = new Automobile();
AutomobileElettrica yourCar = new AutomobileElettrica();
myCar = yourCar;
```

### Assegnamento polimorfico

Ad un oggetto di tipo statico **T** si può *sempre assegnare* un oggetto cui tipo statico **S** è *sottotipo di **T*** 
	ma *non viceversa*

Consente che tipo dinamico possa essere sottotipo di quello statico:
	`Automobile myCar = new AutomobileElettrica();`

Compilatore verifica che ogni oggetto venga manipolato correttamente solo in base a tipo statico, garantendo che a runtime non sorgano errori operando su oggetto cui tipo dinamico è sottotipo del tipo statico.

```java
AutomobileElettrica yourCar = new AutomobileElettrica("E1");
Automobile myCar = new Automobile("Ford");

myCar = yourCar; // legal assignment
// 'AutomobileElettrica' is subtype of 'Automobile'
// after assignment 'myCar' has static type 'Automobile' and dynamic type 'AutomobileElettrica'
// 'myCar' and 'yourCar' point to the same object, Ford object no longer referenced
```

#### Chiamata metodo

```java
Automobile myCar = new AutomobileElettrica();
myCar.puoPartire(); // OK
	//metodo di 'Automobile'
myCar.accendi(); // OK
	//metodo di 'Automobile' con possibile override di 'AutomobileElettrica'
myCar.ricarica(); // ERROR
	// 'ricarica()' NON è metodo di 'Automobile'

AutomobileElettrica yourCar = new AutomobileElettrica();
yourCar.ricarica(); // OK
	// metodo di 'AutomobileElettrica'
```


### Binding dinamico

A fronte di invocazione `x.f(x1,...,xn)` implementazione scelta per metodo **f** dipende da tipo *dinamico* di **x**, non da tipo statico.

Legame (***binding***) tra metodo invocato e metodo attivato è *dinamico*, dipende da *tipo attuale* dell'oggetto.

***Es.***
```java
public class UsaAutomobile{
	public static void partenza(Automobile a){
		a.accendi(); // ridefinito in 'AutomobileElettrica'
	}
	
	public static void main(String[] args){
		Automobile a1 = new Automobile("Ford");
		Automobile a2 = new AutomobileElettrica("T");
		
		a1.accendi();
			// a run-time chiama implementazione di 'Automobile'
		a2.accendi();
			// a run-time chiama implementazione di 'AutomobileElettrica'
		partenza(a2);
			// solo a run-time si può conoscere tipo effettivo
	}
}
```

*Dettaglio:*
```java
public static void partenza(Automobile a){
	a.accendi();
}
```
Implementazione di metodo **accendi()** nota solo quando accendi viene chiamato
	ovvero **run-time**
Compilatore genera codice che *cerca implementazione giusta* in base a tipo effettivo di **a** che esegue metodo
	noto come **dispatching**, avviene in maniera dinamica

### Overloading vs. Overriding

**Overriding** non va confuso con **overloading**.

```java
public class Punto2D{
	public float distanza(Punto2D p){
		...
	}
}

public class Punto3D extends Punto2D{
	public float distanza(Punto3D p){
		... // OVERLOADING
	}
}
```
Metodo **distanza()** di **Punto3D** ha intestazione diversa di **distanza** dichiarato in **Punto2D**:
```java
Punto2D p = new Punto3D();
p.distanza(p);
	// chiama Punto2D.distanza(Punto2D), NOT overriding
```
*Non è overriding*:
	non si applica **binding dinamico**

| Overloading                                        | Overriding                        |
| -------------------------------------------------- | --------------------------------- |
| Same method name                                   | Same method name                  |
| Different parameters                               | Same method signature             |
| Resolved at compile-time                           | Resolved at run-time              |
| Depends on static types of reference and arguments | Depends on dynamic type of object |
### Regola chiamata metodi

Compilatore quando trova chiamata di metodo `x.m(p)` risolve *staticamente* overloading, individuando signature del metodo chiamato *in base al tipo statico **P** del parametro attuale **p** e al tipo statico **X** di **x***.

**Binding dinamico** si applica *a run-time*:
	codice sceglie a run-time metodo "*più vicino*" tra quelli che hanno prototipo `X.m(P)` *stabilito staticamente* risalendo gerarchia

***Es.***
```java
public class Punto2D{
	public float distanza(Punto2D p){...}
}
public class Punto3D extends Punto2D{
	public float distanza(Punto3D p){...}
}

public void static main(String[] args){
	Punto2D p1, p2;
	Punto3D p3;
	
	p1 = new Punto2D(3,7); // static and dynamic 'Punto2D'
	p2 = new Punto3D(3,7,4); // static 'Punto2D', dynamic 'Punto3D'
	
	System.out.println(p1.distanza(p2)); // metodo Punto2D
	System.out.println(p2.distanza(p2)); // metodo Punto2D
	
	p3 = new Punto3D(6,7,5); // static and dynamic 'Punto3D'
	
	System.out.println(p2.distanza(p3)); 
		// metodo 'Punto2D', static type of 'p2' is 'Punto2D'
	System.out.println(p3.distanza(p1));
		// metodo 'Punto2D', argument static type of 'p2' is 'Punto2D'
	System.out.println(p3.distanza(p2));
		// metodo 'Punto2D', argument static type of 'p2' is 'Punto2D'
	System.out.println(p1.distanza(p3));
		// metodo 'Punto2D', static type of 'p1' is 'Punto2D'
		
	Punto3D p4 = new Punto3D(6,1,5); // static and dynamic 'Punto3D'
	
	System.out.println(p3.distanza(p4));
		// metodo 'Punto3D', 'p3' and argument 'p4' static type 'Punto3D'
}
```

### Classi/Metodi astratti

**Metodo astratto** è un metodo per il quale *non viene specificata implementazione*.

**Classe astratta** può contenere *uno o più* metodi astratti.

**NON è possibile** creare istanze di una classe astratta.

Classi astratte sono molto utili per introdurre *astrazioni* di alto livello.

```java
abstract class Shape{
	static Screen screen = new Screen();
	Shape(){}
	abstract void show();	
}

class Circle extends Shape{
	void show(){
		...
	}
}

Shape s = new Shape(); // ERROR
Circle c = new Circle(); // OK
Shape s = new Circle(); // OK
```

### Classi/metodi final

Se vogliamo *impedire creazione sottoclassi* di una certa classe la definiamo come **final**.

```java
final class C{...}
class C1 extends C{...} // ERROR
```

Se vogliamo *impedire overriding* di un metodo lo definiamo come **final**.

```java
class C{
	final void f(){...}
}
class C1 extends C{
	void f(){...} // ERROR
}
```

### Limiti ereditarietà semplice

Ereditarietà on permette descrizione numerose situazioni reali:
	supponiamo classe **Giocattolo** e classe **Automobile**,
	in assenza ereditarietà *multipla* non posso definire classe **AutomobileGiocattolo**

Soluzione Java:
	distingue gerarchia di *ereditarietà* (*semplice*) e gerarchia di *implementazione* (*multipla*) introducendo costrutto **interface**.


### Interfacce

**Interfaccia** è come classe che può avere *solo attributi costanti* e cui metodo *sono tutti pubblici ed astratti*.

Sintassi:
```java
interface <nome>{
	<lista di definizione di attributi costanti / metodi privi di corpo>
}
```

Attributi dichiarati in una interfaccia sono
- visibili alla classe che la implementa
- **immutabili** (*static final*)

***Es.***
```java
public interface Scalable{
	int SMALL=0, MEDIUM=1, BIG=2; // static final
	void setScale(int size); // public abstract
}
```
*implicitamente equivalente a*
```java
public interface Scalable{
	static final int SMALL=0, MEDIUM=1, BIG=2;
	public abstract void setScale(int size);
}
```

### Ereditarietà interfacce

Una interfaccia *può ereditare* da una o più interfacce.

```java
interface <nome> extends <nome1>,...,<nomeN>{
	...
}
```

### Gerarchia di implementazione

Una classe può ***implementare*** una o più interfacce, ma *estendere al più una classe*.

Se classe non è astratta deve fornire implementazione per ***tutti** i metodi presenti* nelle interfacce che implementa, altrimenti classe è astratta.

dunque
- **Classi astratte**:
	possono avere metodi implementati *e non* implementati
- **Interfacce**:
	possono avere *solo* metodi non implementati
- **Classi concrete**:
	hanno *tutti* metodi implementati

***Es. Classe astratta***
```java
abstract class TwoDimFigure{
	public abstract double area();
	public abstract double perimeter();
	public abstract void printInfo();
	public void setOutlineColor(Color cc){
		// code to set the color
	}
	public void setInsideColor(Color cc){
		// code to set the color
	}
}
// has both abstract and concrete methods
```

***Es. Interfaccia***
```java
public interface Shape{
	public String baseclass = "shape";
	public void draw();
}
// attributes are implicitly static and final, methods are implicitly abstract

public class Circle implements Shape{
	public void draw(){
		System.out.println("Drawing Cirlce here");
	}
}

public class Main{
	public static void main(String[] args){
		Shape circleshape = new Circle();
		circleshape.draw();
	}
}
```


### Sintesi

- **Incapsulamento**:
	oggetti nascondono il loro stato e parte del loro comportamento

- **Ereditarietà**:
	ogni sottoclasse eredita tutte le proprietà delle superclassi

- **Polimorfismo**:
	stessa interfaccia anche per tipi di dati diversi



## Conversioni automatiche di tipo

### Promozioni

***Type promotion*** sono conversioni automatiche di un tipo di dato verso un altro tipo per rappresentare insieme più ampio di valori.

| Originale | Promozione                      |
| --------- | ------------------------------- |
| byte      | short, int, long, float, double |
| short     | int, long, float, double        |
| int       | long, float, double             |
| long      | float, double                   |
| float     | double                          |
| char      | int, long, float, double        |
#### ***es.*** Operazioni matematiche
```java
int a = 10;
long b = 20;

int result = a + b; // ERROR
long result = a + b;

int result = (int)(a + b) // CASTING
// technically non un errore, ma potresti perdere informazioni
```

**NOTE**: `byte + byte` automaticamente convertito in `int` anche se rappresentabile per scelta di Java.

| Operazione    | Tipo risultato |
| ------------- | -------------- |
| byte + byte   | int            |
| short + short | int            |
| char + char   | int            |
| int + int     | int            |
| int + long    | long           |
| int + float   | float          |
| int + double  | double         |
#### Widening conversion

Possiamo assegnare automaticamente da tipo più piccolo a più grande:
```java
int a = 10;
long b = a; // int -> long
float c = b; // long -> float
double d = c; // float -> double
```

**NOTA**: il ***narrowing conversion*** ha bisogno di casting *esplicito*.

#### Conversione passando parametro a metodo

```java
public static void printDouble(double d){
	System.out.println(d);
}

public static void main(String[] args){
	int a = 10;
	printDouble(a); // int -> double
}
```

#### Valori restituiti da metodo

```java
public static double getValue(){
	int a = 10;
	return a; // int -> double
}
```

#### Concatenazione string

```java
int age = 20;

String text = "Age: " + age; // age diventa String
```


### Conversioni forzate (*casting*)

Possibile forzare una conversione di tipo attraverso operatore di **casting**:
	`(<tipo>)<espressione>`

Consentite le seguenti conversioni forzate tra tipi primitivi:

| Tipo originale | Tipo forzato                        |
| -------------- | ----------------------------------- |
| short          | byte, char                          |
| char           | byte, short                         |
| int            | byte, short, char                   |
| long           | byte, short, char, int              |
| float          | byte, short, char, int, long        |
| double         | byte, short, char, int, long, float |
| byte           | char                                |

Possibile forzare esplicitamente conversione da tipo riferimento **T** ad un sottotipo **T1** purche tipo dinamico dell'espressione che convertiamo *sia sottotipo di **T1***.

```java
Animale a = ... ;
Gatto mao = ... ; // eredita da 'Animale'

a = mao; // OK, assegnazione polimorfica (UPCASTING)

mao = (Gatto)a; // (DOWNCASTING) OK solo se 'a' è dinamicamente un 'Gatto'
// dunque solo se 'Animale a = new Gatto();'
// se 'Animale a = new Animale();' ERROR
```

### *instanceof*

Per evitare errori runtime e stabilire tipo dinamico di un oggeto si può usare operatore ***instanceof***.

```java
Object a;
int i = System.in.read(); // read one byte from standard input
// returned value is 'int', 'A' returns 65
// EOF returns -1

if (i>0)
	a = new String();
else
	a = new Integer(5);

if (a instanceof String)
	return a.equals("abcd")
```

### *instanceof* con *equals*

```java
public class Data{
	private int giorno;
	private int mese;
	private int anno;
	
	public int leggiGiorno(){ ... }
	
	public boolean equals(Object o){
		if (!(o instaceof Data)) // if 'o' is not a 'Data' object
			return false; // then get fucked
		
		Data d = (Data)o; // convert 'o' to 'Data' reference (CASTING)
		// need to cast to type to be able to access its members
		
		return (giorno == d.giorno && mese = d.mese && anno == d.anno);
	}
}
```



## Gestione eccezioni

Metodo deve poter segnalare *impossibilità* di produrre un risultato significativo o propria *terminazione scorretta*.
***Es.***
- apertura file che non esiste
- calcolo radice quadrata di un numero negativo

#### SOLUZIONI:

- **terminazione** del programma

- **restituire** valore convenzionale che rappresenti l'errore
	può non essere fattibile
	oppure il chiamante potrebbe dimenticarsi di controllare

- portare programma in **stato scorretto**
	variabile globale **ERROR**
	chiamante deve ricordarsi di controllare

- usare **metodo predefinito** per gestione errori
	chiama metodo **ERROR( ... )**
		centralizza gestione errori ma rende difficoltoso il ripristino


### Gestione esplicita eccezioni

Una procedura può terminare normalmente con un risultato valido oppure *"sollevando" un'eccezione*.

Un'**eccezione** è oggetto speciale restituito dal metodo, segnalate al chiamante che può gestirle in maniera opportuna.

Eccezioni hanno un tipo **(Classe)**
	***es.*** `DivisionByZeroException`, `NullPointerException`

Eccezioni possono contenere dati che danno indicazioni su problema.

Eccezioni possono essere definite da utente.


### Eccezioni

**Eccezione** può essere catturata e gestita attraverso costrutto **try**/**catch**:
	`try {<blocco>} catch(ClasseEccezione e) {<codice di gestione>}`

```java
try{
	x = x/y:
} catch(DivisionByZeroException e){	// 'e' è oggetto eccezione
	// codice per gestire eccezione
	// possibile usare 'e'
}
// codice da eseguire se non c'è stata eccezione
// oppure se catch ha recuperato da eccezione
```

### Rami catch

Un **ramo *catch(Ex e)*** può gestire un'eccezione di tipo **T** se **T** è di tipo **Ex** o **T** è sottotipo di **Ex**.

Più clausole catch possono seguire *stesso blocco **try***, ognuna cattura eccezione del proprio tipo.

```java
public void faiQualcosa(){
	try{
		leggiFile();
	} catch(FileInesistenteException fi){
		System.out.println("Il file " + fi.getNomeFile() + " non esiste.");
	} catch(FileDanneggiatoException fd){
		System.out.println("Il file " + fd.getNomeFile() + " è danneggiato.");
	}
}
```

### Propagazione eccezioni

 1. Si termina esecuzione del blocco di codice in cui si è verificata eccezione.
 2. Se blocco di codice *corrente* è blocco **try**/**catch** ed *esiste* un catch in grado di gestire eccezione, passa controllo a primo di tali rami catch. Completato blocco catch opportuno passa alla prima istruzione *dopo* blocco **try**/**catch**
	 *altrimenti*...
 3. Risale blocchi di codice più *esterni* fino a trovare blocco **try**/**catch** in grado di gestire eccezione
	 *altrimenti*...
4. Eccezione viene propagata  al chiamante finchè non trova blocco **try**/**catch** in grado di gestire eccezione
	*altrimenti*...
5. Programma *termina*.

### Ramo *finally*

Blocco **try**/**catch** può avere un ramo **finally** in aggiunta a rami **catch**.

Ramo **finally** viene *comunque eseguito*
- se blocco **try** *non solleva* eccezioni
- se blocco **try** solleva eccezioni *gestite* da un **catch**
	ramo **finally** eseguito *dopo* il ramo **catch** che gestisce eccezione
- se blocco **try** solleva eccezioni *non gestite* da un catch

***Es.***
```java
public class Prova{
	public void read(String fileName){
		try{
			FileInputStream f = new FileInputStream(fileName);
			// codice che usa 'f'
		} catch(IOException ex){
			...
		} finally{ // comunque eseguito, exception o meno (gestita o non)
			f.close();
		}
	}
}
```

### Metodi con eccezioni

Metodo può terminare sollevando un eccezione dichiarando nella sua interfaccia per mezzo di clausola **throws**.

***Es.*** segnalare un comportamento anomalo incontrato durante esecuzione istruzione
```java
public int leggiInteroDaInput() throws IOException { ... }
```
***Es.*** notificare violazione di precondizione su operazione
```java
public int factorial(int n) throws NegativeException { ... }
```
***Es.*** restituire un valore convenzionale
```java
public int search(int[] a, int x) throws NullPointerException, NotFoundException { ... }
```

### Sollevare eccezioni

Per sollevare esplicitamente eccezione si usa comando **throw** seguito da oggetto (del tipo dell'eccezione) da "lanciare" al chiamante.

**Informalmente**: *termina* esecuzione del blocco di codice che lo contiene *generando un eccezione* del tipo specificato.

***Es.***
```java
public int factorial(int n) throws NegativeException{
	if (n<0)
		throw new NegativeException;
	else if (n == 0 || n == 1)
		return 1;
	else
		return (n * factorial(n-1));
}
```

### Tipi di eccezioni

Eccezioni definite tramite classi, sottotipo del tipo **Throwable**.

**Gerarchia**:
- **Throwable**
	- **Error**
	- **Exception**
		- ***Checked***
		- **RuntimeException**
			- ***Unchecked***


### Eccezioni *checked*

*Devono essere dichiarate* dai metodo che possono sollevarle, altrimneti errore di compilazione.

Quando metodo **M1** invoca metodo **M2** che *può sollevare* eccezione di tipo **Ex** (*checked*):
- invocazione di **M2** in **M1** avviene internamente ad un blocco **try**/**catch** che gestisce eccezioni di tipo **Ex**
	dunque **M1** *gestisce* eccezione
*OPPURE*
- tipo **Ex** (o suo supertipo) fa parte di eccezioni dichiarate nella clausola **throws** del metodo **M1**
	dunque **M1** *propaga* eccezione

### Eccezioni *unchecked*

Possono propagarsi *senza* essere dichiarate in alcuna intestazione di metodo e senza essere gestite da blocco **try**/**catch**.
	può essere utile includerle in **throws** per esplicitare presenza
	dichiarazione *irrilevante per compilatore*

Uso di eccezioni **unchecked** dovrebbe essere *limitato* a casi in cui
- si tratta di eccezione di tipo *aritmetico logico*
- c'è modo conveniente e poco costoso per evitare eccezione
	*es.* eccezioni artimetiche: posso sempre controllare prima di eseguire calcolo
	*es.* array: eccezioni tipo **OutOfBoundException** possono essere evitate controllando in anticipo valore attributo **length** di array
- usata solo in contesto ristretto

### Definizione nuove eccezioni

Oggetti di qualunque tipo **T** definito da utente possono essere usati per sollevare/propagare eccezioni se **T** è definito come sottotipo di classe *Exception* oppure *RuntimeException*.

Può possedere *attributi/metodi propri*.
	usati per fornire informazioni aggiuntive al gestore eccezione

```java
public class NewKindOfException extends Exception{ // CHECKED
	public NewKindOfException(){
		super();
	}
	public NewKindOfException(String s){
		super(s);
	}
	// due costruttori richiamano a costruttori di 'Exception'
}

// ... ...

throw new NewKindOfException("problema")
try{ 
	... 
} catch(NewKindOfException ecc){
	String s = ecc.toString(); // convert 'ecc' to String
	System.out.println(s);
}
```

### Eccezioni con un costruttore

```java
public class ProvaEcc{
	public static void main(String[] args){
		int g,m,a;
		Data d;
		
		... // leggi 'g','m','a'
		
		try{
			d = new Data(g,m,a);
		} catch(DataIllegaleException e){
			System.out.println("Inserita una data illegale");
			System.exit(-1);
		}
	}
}

public class Data{
	private int giorno, mese, anno;
	
	private boolean corretta(int g, int m, int a){
		... // controlla che data sia corretta
	}
	
	public Data(int g, int m, int a) throws DataIllegaleException{
		if(!corretta(g,m,a))
			throw new DataIllegaleException();
		
		giorno = g;
		mese = m;
		anno = a;
	}
}

class DataIllegaleException extends Exception{};
```


### Masking

Dopo gestione eccezione *esecuzione continua* seguendo normale flusso programma.
	eccezione gestita e *non si propaga* al chiamante

```java
public static boolean sorted(int[] a){
	int prev;
	try{
		prev = a[0]; // lancia eccezione se array è vuoto
	} catch (IndexOutOfBoundsException e){
		return true; // eccezione viene gestita, NON si propaga a chiamante
	}
	for (int i=1, i<a.length; i++){
		if(prev <= a[i])
			prev = a[i];
		else
			return false;
	}
	return true;
}
// in case of 'IndexOutOfBoundsException' caller of 'sorted' never knows it occured
```

### Tips & tricks

- Aggiungere dati correlati con eccezione anche *indicazione del metodo* che l'ha sollevata.

- Caso in cui gestione di un'eccezione comporti *ulteriore* eccezione (**reflecting**), *conservare informazioni* da una eccezione alla successiva.

- Per quanto possibile scegliere liberamente nomi di nuove eccezioni definite, convenzionalmente terminano con parola *Exception*.

- Può essere utile prevedere un *package* contente tutte nuovi eccezioni definite.
	a volte conviene definire eccezioni come *classi private*



## Collections

Unified library of *interfaces* and *implementations* for **storing and manipulating groups of objects**.

- **COLLECTIONS**
	- **List**
	- **Set**
	- **Queue**

- **MAP**

Each interface has *multiple implementations* with different performance trade-offs.

### List

Le **liste** (***list***) sono tipo di dato che rappresenta *liste dinamiche*.

Diverse implementazioni:
- *ArrayList*
- *LinkedList*
-  ...
con differenti costi insierimento/cancellazione, ...

Sono parametriche (*generiche*) rispetto a tipo di oggetti contenuti
	`List<Integer>`, `List<String>`, ...


```java
import java.util.ArrayList;

List<Person> team = new ArrayList<Person>();

team.add(new Person("Bob"));
team.add(new Person("Joe"));

team.size();
```


Metodi `add(indice, oggetto)` e `remove(indice)` aggiungono e tolgono un elemento nella posizione indicata, alterando lunghezza List.
```java
team.add(1, new Person("Sue"));
team.remove(0);

team.add(new Person ("Giovanni")); 
// no index = APPEND (add to end of the list)
```

Metodi `get(indice)` e `set(indice, oggetto)` permettono di accedere ad elementi in specifica posizione.
```java
team.get(1);
// restituisce seconda persona in lista 'team' (indice 1)

team.set(0, new Person("Mary"));
// sostituisce prima persona in lista 'team' (indice 0)
```

Metodo **set** non deve essere usato per inserire elemento in posizione che non c'è
```java
team.set(4, new Person("Jack")); // ERROR
```
solo per sostituire oggetto già presente in quella posizione.

Costo di **list** dipende da implementazione specifica con **add**, **remove** considerate operazioni "costose".
	comporta *traslare* elementi array

### Genericità e sottotipi

```java
List<String> ls = new ArrayList<String>();
// create ArrayList with only 'String' objects

List<Object> lo = ls; // ERROR
// while 'String extends Object'
// 'List<String>' is NOT a subtype of 'List<Object>'
// "INVARIANCE OF GENERICS"
// let's imagine it were possible

lo.add(new Object()); // add 'Object' to 'List<String>'
// (violating type safety)

String s = ls.get(0); // try to assign 'Object' to 'String'
// would cause 'ClassCastException' on runtime
```

In generale:
	con **Gen**<**T**> classe generica, 
	se **ClassB** è sottoclasse di **ClassA** 
	allora **Gen**<**ClassB**> *NON* è sottoclasse di **Gen**<**ClassA**>

Per rendere corretto inserimento dobbiamo chiamare metodo generico **fromArrayToCollection** con parametri cui tipo dell'elemento della collezione sia *supertipo* di quello dell'array:
```java
static <T> void fromArrayToCollection(T[] a, Collection<T> c){
	for (T o : a){
		c.add(o);
	}
}
```
*non è necessario* indicare esplictamente parametri attuali in corrispondenza ai parametri formali di un metodo generico (inferibile da compilatore).

***Es.***
```java
String[] sa = new String[100]

Collection<String> cs = new ArrayList<String>();
fromArrayToCollection(sa, cs); // 'T' inferred to be type 'String'
// equivalent to fromArrayToCollection(String[]a, Collection<String> c);

Collection<Object> co = new ArrayList<Object>();
fromArrayToCollection(sa, co); // 'T' inferred to be type 'Object'
// CORRECT since 'Object' is supertype of 'String'
// equivalent to fromArrayToCollection(Object[]a, Collection<Object> c);

Integer[] ia = new Integer[100];
fromArrayToCollection(ia, cs); // ERROR, 'String' NOT supertype of 'Integer'
```

### Iterazioni

Definendo nuovo tipo come collezione di oggetti si vorrebbe anche **operazione che consenta iterazioni**.

Se collezione implementa **List**, facile:
	organizzazione lineare di elementi, accesso mediante indice

Con altre collezioni? *Non sempre banale.*

Oggetti detti **iteratori** sono in grado di "spostarsi" su elementi dei contenitori, rappresentando il concetto di "*puntatore ad ogni elemento del contenitore*".
	permette di "scorrere" senza il bisogno di conoscere l'effettivo tipo degli elementi

### Interfaccia **Iterator**

in **java.util**

```java
public interface Iterator<E>{
	public boolean hasNext();
	public E next() throws NoSuchElementException;
	public void remove(); // optional
}
```

*citazione*:
There's not much you can do with Java **Iterator** except
- ask collection to hand you an Iterator using method called **iterator()** which will return first element in sequence on your first call to its **next()** method
- get the next object in sequence with **next()**
- see if there are any more objects in the sequence with **hasNext()**
- remove *last element returned* by iterator with **remove()**

### Interfaccia **Iterable**

Per standardizzare uso iteratori, esiste anche interfaccia **Iterable**.
	in **java.lang**

Classi che implementano interfaccia **Iterable** sono tipicamente collezioni che *forniscono* metodo di nome standard **iterator()** per ottenere oggetto iteratore.

Necessario implementare **Iterable** se si vuole costruire collezione da usare con **for** generalizzato

***Es.** Iteratore per **IntSet***
```java
public static boolean stampa(IntSet set){
	for(Iterator<Integer> itr = set.elements(); itr.hasNext();)
		system.out.println(itr.next());
}

public static boolean insiemePositivo(IntSet set){
	for(Iterator<Integer> itr = set.elements(); itr.hasNext();)
		if(itr.next()<0)
			return false;
		return true;
}
```

Astrazione su controllo **molto potente**
	"the true power of the Iterator: the ability to *separate the operation* of *traversing* a sequence from the *underlying structure* of that sequence"

```java
public class Iterations{
	
	// GENERIC METHODS
	
	public static <E> void printAll(Iterator<E> itr){
		while(itr.hasNext()) // "as long as there is another element"
			System.out.println(itr.next());
			// NOTE: automatic conversion to 'String'
	}
	
	public static <E> boolean cerca(Iterator<E> itr, E o){
	// 'itr' to examine elements, 'o' object to be found
		while(itr.hasNext()){ // "as long as there is another element"
			if(o.equals(itr.next())) // compares fetched element with object to be found
				return true; // "found"
		}
		return false; // "not found"
	}
}
```

#### Implementazione con classe interna

```java
public class Poly implements Iterable<Integer>{
	private int[] trms; // coefficienti dei termini
	private int deg; // grado polinomio
	
	public Iterator<Integer> iterator(){
		return new PolyGen();
		// oppure 'new PolyGen(this)' se usiamo classe esterna
	}
	
	// CLASSE INTERNA
	private class PolyGen implements Iterator<Integer>{
		...
	}
}
```

#### Implementazione con classe esterna

```java
import java.util.Iterator;
import java.util.NoSuchElementException;

// restituisce grado (dei termini non nulli)
class PolyGen implements Iterator<Integer>{
	private Poly p; // 'Poly' da iterare
	private int n; // primo elemento non "consumato"
	
	PolyGen(Poly lui){
		p = lui;
		n = 0;
	}
	
	public boolean hasNext(){
		while(n <= p.deg){
			if(p.terms[n] != 0)
				return true;
			else
				n++;
		}
		return false;
	}
	
	public Integer next() throws NoSuchElementException{
		if(hasNext())
			return p.trms[n++];
		else
			throw new NoSuchElementException("Poly.terms");
	}
}
```


Un iteratore *può non fare parte di una classe*, ma essere procedura *statica* "stand-alone"
	**es.** generatore (*di numeri primi, di sequenza Fibonacci, ...* )

Per questo motivo classe interna definita come *static*:
	metodo static di classe *non può* accedere a costruttore di classe interna non static.

```java
public class Nums{
	public static Iterator<Integer> allFibos(){
		return new FibosGen();
	}
	
	private static class FibosGen implements Iterator<Integer>{
		private int prev1, prev2; // ultimi due generati
		private int nextFib;
		
		FibosGen(){
			prev2=1; prev1=0
		}
		
		public boolean hasNext(){
			return true;
		}
		public Integer next(){
			nextFib = prev1 + prev2;
			prev2=prev1;
			prev1=nextFib;
			return nextFib;
		}
	}
}

public static void printFibos(int m){
	Iterator<Integer> g = Nums.allFibos();
	while(g.hasNext()){
		int p = g.next();
		if(p>m)
			return;
		System.out.println("Il prox Fibonacci è " + p);
	}
}
```


### Metodo **remove**

**remove** è operazione opzionale.
	se non implementata ed invocata throw *Unsopported OperationException*

Raramente utile modificare collezione *durante* iterazione, spesso modifica alla fine.
	**es.** trovo elemento e lo elimino, poi iteratore non più usato

Semantica di **remove()**
- elimina da collezione ultimo elemento restituito da **next()** se:
	- chiamato una sola volta per ogni chiamata di **next()**
	- collezione non viene modificata in qualsiasi altro modo durante iterazione
- *altrimenti*
	- viene lanciata *IllegalStateException* se metodo **next()** non chiamato oppure se **remove()** già invocato dopo ultima chamata **next()**
	- semantica della **remove()** *non specificata* se collezione modificata in altro modo diverso dalla **remove** durante iterazione



## Input/Output

### Input

Costruire scanner collegato allo "*standard input stream*" **System.in**, poi usare metodi della classe **Scanner**

- **nextLine()** 
	legge prossima riga

- **next()**
	legge prossima stringa fino a spazio

- **nextInt()**
	legge prosismo int

- **nextDouble()**
	legge prosismo double

- **hasNext()**
	dice se c'è stringa in input

- **hasNextInt()**, **nextFloat()**, **nextBoolean()**, ...
	*tutti equiparabili as seen above*

### Output

**System.out** oltre a **println** già visto, fornisce anche

- **print()**
	print testo *senza andare a nuova riga*
```java
System.out.print("Hello");
System.out.print("World");

// OUTPUT
// HelloWorld
```

- **printf()**
	print testo *formattato*, simile a C
```java
String name = "Alex";
int age = 20;
double height = 1.75;

System.out.printf("Name: %s, Age: %d, Height: %.2f", name, age, height);

// OUTPUT
// Name: Alex, Age: 20, Height: 1.75
```

### Esempio I/O

```java
public static void main(String args[]) {
	Scanner in = new Scanner(System.in);
	System.out.println("Come ti chiami?");
	String nome = in.nextLine();
	System.out.println("Quanti anni hai?");
	int eta = in.nextInt();
	System.out.println("Ciao "+nome+" tra un anno avrai "
	+(eta+1)+" anni");
}

// CONSOLE
// --------
// Come ti chiami?
// > Riccardo
// Quanti anni hai?
// > 28
// Ciao Riccardo tra un anno avrai 29 anni
```



## Annotazioni

- **@Deprecated**
	indica elemento *deprecato* da non continuare ad usare

- **@Override**
	informa compilatore che elemento *sovrascrive* elemento dichiarato in una superclasse
	*aiuta ad evitare errori*

- **@SuppressWarnings**
	chiede al compilatore di *non generare warnings* per quel metodo
	*@SuppressWarnings({"unchecked", "deprecation"})*
