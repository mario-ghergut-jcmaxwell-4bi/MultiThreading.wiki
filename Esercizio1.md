In questo esercizio ho imparato a: 
<br>-Dare  un tempo casuale per fare qualsiasi cosa (in questo caso per dare il tempo di countdown tra un numero e l altro)
<br>Random random = new Random(); 
<br>int j = numeroMinore; 
<br>int n = numeroMaggiore - j; 
<br>int k = random.nextInt(n) + j; 
<br>questo e il codice utilizzato per dare un numero casuale
<br>a usare i thread:
<br>per creare un thread si deve utilizzare il seguente codice
<br>Thread nomeThread = new Thread (new classe(parametri));
<br>per utilizzare i thread bisogna avviarli con
<br>nomeThread.start();
<br>invece stopparli prima che finiscano la loro esecuzione si usa
<br>nomeThread.interrupt()
<br>per mettere in pausa il programma affinché i thread finisce
<br>nomeThread.join()