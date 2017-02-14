## NMT System

Multilingual NMT based on Google's MNMT. Some modifications have been done to Nematus in order to deal with huge corpora and extract the context vectors from the encoder.

* Languages  {De, En, Es, Fr} -- {De, En, Es, Fr}

 * Regular Pairs: De-En, Es-En, Fr-En, Es-Fr (oversampling for De-En)
 * Zero-shot translation for De-Es, De-Fr
 * Domain adaptation for all of them

### Configurations

| System | Factor | Embeddings | Hidden units | Minibatch | VocE1   | BPE (+) |
| ------ | ------ | ---------- | ------------ |   ------  | -----   | ------  |
| W1     | word   | 512        | 1024         |       80  |  80K    |  2K     |
| W2     | word   | 512        |  512         |       80  |  80K    |  2K     |
| W3     | word   | 512        | 2048         |       80  |  80K    |  2K     |

* Learning rate 0.0001
* Adadelta optimisation
* No drop-out


## Corpora

### Pre-processing

 * Normalisation 
 * Tokenisation
 * Truecasing
 * Include <2target> tag for multilinguality
 * Keep only sentences shorter than 50 words
 * Preshuffle

### Vocabulary

We use the vocabulary of the parallel general corpus + monolingual WP in-domain corpus. That increases the raw multilingual vocabulary from 4.246.369 to 6.315.162 tokens. We then learn BPE on this extended corpus, and apply the model to the parallel corpus. We use 80K vocab + 2K for BPE. That will allow to do the in-domain adaptation with the same vocabulary and continue the training on the general models.


### Sizes for General Corpora

    $ wc -lw *

        121.882.342  2.793.358.723  general.tc50shuf.L1
        121.882.342  2.671.476.381  general.tc50shuf.L2

    $ wc -lw *

         15.450.408   332.816.409   general.de-en.3tc50.2de.en
         15.450.408   315.283.887   general.de-en.3tc50.2en.de
         15.450.408   299.833.479   general.de-en.3tc50.de
         15.450.408   317.366.001   general.de-en.3tc50.en
         14.273.895   346.660.810   general.es-en.tc50.2en.es
         14.273.895   315.561.936   general.es-en.tc50.2es.en
         14.273.895   301.288.041   general.es-en.tc50.en
         14.273.895   332.386.915   general.es-en.tc50.es
         15.000.000   371.319.463   general.es-fr.1tc50.2es.fr
         15.000.000   362.536.992   general.es-fr.1tc50.2fr.es
         15.000.000   347.536.992   general.es-fr.1tc50.es
         15.000.000   356.319.463   general.es-fr.1tc50.fr
         16.216.868   397.490.998   general.fr-en.tc50.2en.fr
         16.216.868   351.688.228   general.fr-en.tc50.2fr.en
         16.216.868   335.471.360   general.fr-en.tc50.en
         16.216.868   381.274.130   general.fr-en.tc50.fr

#### Validation corpus

    $ wc -lw newstest2012.tc50shuf.L*

         22.034  518.712 newstest2012.tc50shuf.L1
         22.034  497.030 newstest2012.tc50shuf.L2

    $  wc -wl newstest2012.tc.2*

          3.003   75.991 newstest2012.tc.2de.en
          3.003   75.606 newstest2012.tc.2en.de
          3.003   81.890 newstest2012.tc.2en.es
          3.003   84.800 newstest2012.tc.2en.fr
          3.003   75.991 newstest2012.tc.2es.en
          3.003   84.800 newstest2012.tc.2es.fr
          3.003   75.991 newstest2012.tc.2fr.en
          3.003   81.890 newstest2012.tc.2fr.es
         24.024  636.959 total
