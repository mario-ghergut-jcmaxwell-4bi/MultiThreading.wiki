In questo esercizio ho imparato a usare i threads.
Dare  un tempo casuale per fare qualsiasi cosa (in questo caso per dare il tempo di countdown tra un numero e l altro)
Random random = new Random(); 
int j = numeroMinore; 
int n = numeroMaggiore - j; 
int k = random.nextInt(n) + j; 
questo e il codice utilizzato per dare un numero casuale