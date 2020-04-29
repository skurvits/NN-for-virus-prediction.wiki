## Idea 1: Baltimore classification
The majority of viruses in the ViralMiner dataset are DNA viruses. Viruses can be most broadly classified by the Baltimore classification model. This model separates all viruses based on their genome structure as following:
 *     I: dsDNA viruses (e.g. Adenoviruses, Herpesviruses, Poxviruses)
 *     II: ssDNA viruses (+ strand or "sense") DNA (e.g. Parvoviruses)
 *     III: dsRNA viruses (e.g. Reoviruses)
 *     IV: (+)ssRNA viruses (+ strand or sense) RNA (e.g. Coronaviruses, Picornaviruses, Togaviruses)
 *     V: (−)ssRNA viruses (− strand or antisense) RNA (e.g. Orthomyxoviruses, Rhabdoviruses)
 *     VI: ssRNA-RT viruses (+ strand or sense) RNA with DNA intermediate in life-cycle (e.g. Retroviruses)
 *     VII: dsDNA-RT viruses DNA with RNA intermediate in life-cycle (e.g. Hepadnaviruses)


Our dataset had 9 dsDNA Virus families, 6 ssDNA families and 1 ssRNA virus family. Would it be possible to classify viruses further by the Baltimore classification?

## Idea 2: Transposons detection
* https://peerj.com/articles/8311.pdf 
* http://urgi.versailles.inra.fr/repetdb/begin.do
* Potential database: https://botserv2.uzh.ch/kelldata/trep-db/downloadFiles.html 



## Idea 3: Data generation classes
* Random such that each nucleotide has 1/4 of probability to be next.
* Generate sequence by using 3-letter codons matching for protein synthesis.
* Generate sequence with lots of repetition.
* Generate sequence with lots of palindromic elements.
* https://www.niehs.nih.gov/research/resources/software/biostatistics/art/index.cfm
* Real data collected from: https://www.ncbi.nlm.nih.gov/genome/doc/ftpfaq/#downloadservice 

***
