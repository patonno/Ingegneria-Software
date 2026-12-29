## Parallelismo

Programma in cui diverse task evolono *in parallelo* da punto di vista logico.

Possono evolvere in *parallelismo fisico*
	max. parallelismo fisico = ogni attività ha a disposizione un processore fisico

Altrimenti possono venir eseguite da processori condivisi secondo modalità decise da *scheduler* generalmente non controllabile da programmatore.

**Processo**:
- programma eseguibile caricato in memoria
- ha un suo spazio di indirizzi
	variabili e strutture dati in memoria
- ogni processo esegue un diverso programma
- i provessi comunicano via OS, files, rete
- può contenere più *thread*

**Thread** è attivita logica *sequenziale* che *condivide spazio di indirizzamento* con altri thread del processo e comunica via *variabili condivise*.
	Ha un suo contesto di esecuzione (Program counter, variabili locali).
	Spesso definito come "*light-weight process*".

## Thread

1. Definire classe che eredita da **Thread** e contiene metodo **run()**
```java
class ListSorter extends Thread{
	...
	
	public void run(){
		// statement del thread
	}
}
```

2. Creare istanza della classe
	`ListSorter concSorter = new ListSorter(list1);`

3. Invocare metodo **start()** che a sua volta chiama **run()**
	`concSorter.start();`
	**start()** lancia il thread e ritorna immediatamente


#### Esempio

```java
public class A extends Thread{
	public void run(){
		for(int i=0; i<=5; i++)
			System.out.println("From Thread A: i= "+i);
		System.out.println("Exit from A");
	}
}

public class B extends Thread{
	public void run(){
		for(int j=0; j<=5; j++)
			System.out.println("From Thread B: j= "+j);
		System.out.println("Exit from B");
	}
}

public class C extends Thread{
	public void run(){
		 for(int k=0; k<=5; k++)
			System.out.println("From Thread C: k= "+k);
		System.out.println("Exit from C");
	}
}

public class ThreadTest{
	public static void main(String[] args){
		new A().start();
		new B().start();
		new C().start();
	}
}
```
#### Output possibili
**CASO 1**:
```
From Thread A: i= 0
From Thread A: i= 1
From Thread A: i= 2
From Thread A: i= 3
From Thread A: i= 4
From Thread A: i= 5
Exit from A
From Thread B: j= 0
From Thread B: j= 1
From Thread B: j= 2
From Thread B: j= 3
From Thread B: j= 4
From Thread B: j= 5
Exit from B
From Thread C: k= 0
From Thread C: k= 1
From Thread C: k= 2
From Thread C: k= 3
From Thread C: k= 4
From Thread C: k= 5
Exit from C
```

**CASO 2**:
```
From Thread A: i= 0
From Thread A: i= 1
From Thread A: i= 2
From Thread A: i= 3
From Thread A: i= 4
From Thread A: i= 5
Exit from A
From Thread C: k= 0
From Thread C: k= 1
From Thread C: k= 2
From Thread C: k= 3
From Thread C: k= 4
From Thread C: k= 5
From Thread B: j= 0
From Thread B: j= 1
From Thread B: j= 2
From Thread B: j= 3
From Thread B: j= 4
From Thread B: j= 5
Exit from B
Exit from C
```

### Runnable

Classe **Thread** in realtà implementa interfaccia chiamata **Runnable**, che definisce solo metodo **run()** che contiene codice del thread.
	su ciò si basa metodo alternativo per implementazione thread:
	metodo *più generale*, usato per ereditare da qualche classe.

1. Definire classe che implementa interfaccia **Runnable** eventualmente estendendo altra classe e che contiene metodo **run()**
```java
class ListSorter implements Runnable{
	...
	
	public void run(){
		// statement del thread
	}
}
```

2. Creare istanza
	`ListSorter concSorter = new ListSorter(list1);`

3. Creare thread
	`Thread myThread = new Thread(concSorter);`

4. Attivare metodo **run** attraverso metodo **start()**
	`myThread.start();`



## Dati Condivisi

Fondamentale che sequenze di operazioni che *accedono a dati condivisi* vengano eseguite dai diversi thread in **mutua esclusione** (*mutex*).

```java
class ContoCorrente{
	private float saldo;
	public ContoCorrente(float saldoIniz){
		saldo = saldoIniz;
	}
	public void deposito(float soldi){
		saldo += soldi;
	}
	public void prelievo(float soldi){
		saldo -= soldi;
	}
	...
}
```

*Cosa succede se due thread concorrenti cercano l'uno di depositare, l'altro di prelevare da stesso conto?*

### Interferenza

`x += y` oppure `x -= y`:
- lettura di **x**
- lettura di **y**
- calcolo espressione **x+y** o **x-y**
- scrittura in **x**

esecuzione *concorrente* di  `x += y` e `x -= y` può avere uno dei seguenti effetti:
- incrementare **x** di **y**
	viene eseguito **x+y**
- lasciare **x** immutato
	viene eseguito **x+(x-y)** oppure **x-(x+y)**
- decrementare **x** di **y**
	viene eseguito **x-y**

**Fenomento di interferenza**: causado da *interleaving* di operazioni di due o più thread.

### Sequenze atomiche

Sequenze di istruzioni vengano *eseguite in isolamento senza interleaving* con istruzioni di altre sequenze parallele che altri thread potrebbero eseguire.

Parola chiave **synchronized**.

```java
class ContoCorrente{
	private float saldo;
	public ContoCorrente(float saldoIniz){
		saldo = saldoIniz;
	}
	public synchronized void deposito(float soldi){
		saldo += soldi;
	}
	public synchronized void prelievo(float soldi){
		saldo -= soldi;
	}
	...
```

#### Esempio
```java

```