<h1><b>In questo esercizio ho imparato a: </b></h1>
<br><b><h3>Dare  un tempo casuale per fare qualsiasi cosa (in questo caso per dare il tempo di countdown tra un numero e l altro)</b></h3>
<br>Random random = new Random(); 
<br>int j = numeroMinore; 
<br>int n = numeroMaggiore - j; 
<br>int k = random.nextInt(n) + j; 
<br>questo e il codice utilizzato per dare un numero casuale
<br><b><h2>a usare i thread:</b></h2>
<ul>
  <li>per creare un thread si deve utilizzare il seguente codice:
       <br><i>Thread nomeThread = new Thread (new classe(parametri));</i></li>
  <li>per utilizzare i thread bisogna avviarli con:
      <br><i>nomeThread.start();</i> </li>
  <li>invece stopparli prima che finiscano la loro esecuzione si usa:
     <br><i> nomeThread.interrupt()</i></li>
 <li>per mettere in pausa il programma affinché i thread finisce:
     <br><i>nomeThread.join()</i></li>
</ul>
<br><b><h2>Ma cos'è un tread?</b></h2>
<br>Un thread è una divisione di un programma in sottoprogrammi che possono essere eseguiti contemporaneamente al 
     programma principale.

