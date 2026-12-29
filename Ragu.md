
```java
const TEMPO_COTTURA = 4*60; // in minuti
const INTERVALLO_STUDIO = 60;
const TEMPO_MESCOLAMENTO = 3;

function aspetta(minuti){
	return new Promise(resolve => {
		setTimeout(resolve, minuti * 60 * 1000);
	});
}

async function iniziaRagu(){
	ragu.faseIniziale(); // metodo segreto, come la ricetta
	await aspetta(0.1); // grattata di balle post faticata
}

async function mescolaRagu(){
	ragu.mescola(TEMPO_MESCOLAMENTO); // metodo pubblico
}

async function studio(){
	let tempoRimanente = TEMPO_COTTURA;
	while(tempoRimanente > 0){
		const tempoStudio = Math.min(INTERVALLO_STUDIO, tempoRimanente);
		await aspetta(tempoStudio);
		tempoRimanente -= tempoStudio;
	}
	return true;
}

async function main(){
	await iniziaRagu();
	
	let raguPronto = false;
	
	while (!raguPronto){
		raguPronto = await studio();
		if(!raguPronto)
			await mescolaRagu();
	}
	System.out.println("A TAVOLAAAAAAAA!");
}
```