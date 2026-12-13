# Compilatore Piano Formativo

Strumento per compilare il Piano Formativo IeFP e generare il documento Word basato sui modelli del centro. Stessa tecnica e stessa grafica di Chiusura classi: pagina HTML statica con il kit IL (`il-kit.css`), pubblicabile su GitHub Pages o apribile con doppio clic.

## Uso
1. Apri `index.html` (oppure la pagina pubblicata su GitHub Pages) con Chrome o Edge. Serve internet per il font Lato e per la libreria che legge l'Excel degli alunni; i dati restano sul PC.
2. Sezione **0 · Classe e percorso**: scegli la classe. Si compilano codici, annualità, figura, competenze e materie.
3. Facoltativo: trascina nel riquadro **Elenco alunni (ClasseViva)** l'Excel "ricerca alunni" di tutta la scuola. Per la classe scelta compila totale, maschi, femmine, stranieri, paesi di provenienza e ripetenti. Conta solo chi ha stato "Frequenta"; stranieri = prima cittadinanza non italiana (e nessuna seconda cittadinanza italiana); ripetenti = "Volte iscritto" 2 o più. Il file resta nel browser e la pagina tiene solo i conteggi, mai i nomi.
4. Facoltativo: trascina nel riquadro **Pianificazione (Excel)** il file della pianificazione. Dal foglio "struttura" compila, per la classe scelta, le ore di ogni materia (somma dei docenti, supplenze comprese), le ore di flessibilità (area ALTRO) e le ore di stage (righe STAGE). Nelle prime divide le ore di A.P. per blocco (Salone aperto, Incontro con le aziende…) come materie A.P., e controlla che la somma faccia 150. I collegamenti materie-competenze restano quelli di COMP-DISC già presenti nello strumento; i codici "comp. n°" della struttura si usano solo per le materie nuove. Le righe in comune tra due sezioni (es. "3BC") valgono per entrambe.
5. Facoltativo: trascina nel riquadro **Progettazioni di dettaglio (PDD)** l'Excel PDD della classe (un foglio per docente). I blocchi di argomenti di orientamento, IRC, motoria, preparazione stage e affettività diventano la descrizione degli interventi di flessibilità. Il PDD si abbina alla classe con il codice (Id. Progetto).
6. Completa le sezioni 1–6 (intestazione, gruppo classe, ore, competenze e materie, flessibilità, testi). Il lavoro si salva da solo in questo browser.
7. **Esporta in Word (.docx)** scarica il Piano. Il Word contiene anche i dati dello strumento.
8. Per riprendere un Piano trascina il Word generato (o la copia `.json`) nel riquadro **Apri piano precedente**. Funziona anche con un piano fatto a mano in Word: la pagina legge dalle tabelle gruppo classe, date, ore per materia, flessibilità e stage di ogni annualità presente e li mette nelle colonne degli anni precedenti; poi scegli la classe dell'anno da compilare.
9. **Crea anno successivo** passa dalla prima alla seconda, dalla seconda alla terza, mantenendo gli anni precedenti nel documento.

## File
- `index.html`: la pagina, con dentro repertorio, codici classe e modelli Word.
- `il-kit.css`, `favicon.svg`, `il-logo.png`: kit grafico IL, uguali a Chiusura classi.

## Note
- Usa solo dati aggregati (numeri), mai nomi di allievi.
- I dati salvati nel browser restano su quel PC e quel browser: per passare a un altro PC usa il Word o la copia `.json`.
