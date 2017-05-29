<b><h2>cos'è un monitor?</b></h2>
<br>Un Monitor è un oggetto capace di controllare l'interazione tra vari Thread ed è anche in grado di condividere risorse con essi.

<b><h2>cosa sono i metodi synchronized?</b></h2>
I metodi synchronized sono metodi, appartenenti alla classe del Monitor, che gestiscono l'interazione tra i Thread mettendo a disposizione le risorse del Monitor senza che si verifichino conflitti.

<b><h2>I risultati:</b></h2>
<br>I risultati possono essere in due modi uno con synchronized e uno senza
<br><b>synchronized
<br> col metodo synchronized il codice è stato fatto nel modo corretto perché tra i threads non ci sono conflitti e quindi il punteggio in questo caso esce 4
<br>![](https://github.com/mario-ghergut-jcmaxwell-4bi/MultiThreading/blob/es2/Risultato%202%20syc.JPG)
<br><b>senza synchronized</br>
<br> invece col metodo senza synchronized è errato perché tra i threads c'è un conflitto e quindi il punteggio viene errato
<br>![](https://github.com/mario-ghergut-jcmaxwell-4bi/MultiThreading/blob/es2/Risultato%202%20non%20syc.JPG)