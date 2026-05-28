[Доступ к альтернативным последовательностям в организме человека](https://www.ensembl.info/2011/05/20/accessing-non-reference-sequences-in-human/)

[Åtkomst till alternativa sekvenser hos människor](https://www.ensembl.info/2011/05/20/accessing-non-reference-sequences-in-human/)


Åtkomst till alternativa sekvenser hos människor
[20 MAJ 2011](https://www.ensembl.info/2011/05/20/accessing-non-reference-sequences-in-human/)AV [BRONWEN](https://www.ensembl.info/author/bronwen/) · [3 KOMMENTARER](https://www.ensembl.info/2011/05/20/accessing-non-reference-sequences-in-human/#comments)
Har du lagt märke till några konstiga kromosomnamn när du tittar på de mänskliga uppgifterna? Du kanske till exempel ser ut som namn på sekvensregioner som ”Kromosom [HSCHR17_2_CTG4: 68,302,419-68,526,413](http://www.ensembl.org/Homo_sapiens/Location/View?db=core;r=HSCHR17_2_CTG4:68302419-68526413) ” eller ”Kromosom [HG75_PATCH: 34,442,621-34,976,908](http://www.ensembl.org/Homo_sapiens/Location/View?db=core;r=HG75_PATCH:34442621-34976908) ”.

Namnen hänvisar till genomsekvenser som skiljer sig från det genomiska DNA:t i den primära sammansättningen. Dessa alternativa sekvenser finns i två typer: allelsekvenser (haplotyper och nya patchar) och fixa patchar. Haplotyper är kända variationer av den primära sammansättningen, på grund av variationer i den mänskliga genomsekvensen (t.ex. det mycket variabla MHC-locuset som innehåller halpotyperna HSCHR6_MHC_COX, HSCHR6_MHC_SSTO, HSCHR6_MHC_APD, HSCHR6_MHC_DBB, HSCHR6_MHC_MANN, HSCHR6_MHC_MCF och HSCHR6_MHC_QBL). Nya patchar representerar också nya alleliska loci men de är inte nödvändigtvis haplotyper. Fixa patchar är där den primära sammansättningen visade sig vara felaktig, och patchen återspeglar den korrigerade sekvensen. Haplotyper, nya patchar och fixa patchar bestäms av [GRC](http://www.ncbi.nlm.nih.gov/projects/genome/assembly/grc/human/index.shtml) , inte av Ensembl.

I Ensembl-webbläsaren, som i figuren nedan, är allelsekvensen (haplotypiska regioner och nya fläckar) färgad röd och fixeringsfläckarna är färgade gröna . Om du tittar på den översta bilden i Region In Detail för [kromosom 17](http://www.ensembl.org/Homo_sapiens/Location/View?r=17:39402973-40300629) ser du exempel på båda typerna av alternativ sekvens.



 

Det finns flera sätt att visa alternativa sekvenser i Ensembl:

Om du vet namnet på sekvensen du letar efter kan du hitta den genom att söka i vår sökfält.
Du kan visa alternativa sekvensregioner i den översta bilden på valfri platssida, t.ex. Region i detalj, Regionöversikt, Kromosomsammanfattning.
Några alternativa sekvenser finns tillgängliga via BioMart.
Om du är van vid att använda MySQL kan du komma åt listan via tabellen assembly_exception enligt följande:
mysql -uanonymous -hensembldb.ensembl.org -P5306 -Dhomo_sapiens_core_62_37g -e “välj sr2.name som chr_name, exc_seq_region_start,exc_seq_region_end,exc_type,sr1.name som alternate_seq_name,seq_region_start, seq_region_end från assembly_exception ae, seq_region sr1, seq_region sr2 där sr1.seq_region_id=ae.seq_region_id och sr2.seq_region_id=ae.exc_seq_region_id sorterade efter chr_name,exc_seq_region_start”

[Klicka här för en fullständig lista över alternativa e62-sekvenser](https://www.ensembl.info/wp-content/uploads/2011/05/alternate_sequence_e622.pdf)
Det är också enkelt att hämta de alternativa sekvenserna med hjälp av vårt [API](http://www.ensembl.org/info/docs/api/index.html) . [Klicka här för ett exempelskript](https://www.ensembl.info/wp-content/uploads/2011/05/print_alternate_loci.pl_3.pdf) .
$slices = $slice_adaptor->fetch_all( 'översta nivå', undef, 1 );

eller

$assembly_exception_features = $assembly_exception_feature_adaptor->fetch_all_by_Slice($slice);

När API:et används kallas den primära sammansättningen för "referens"-sekvensen och de alternativa sekvenserna kallas för "icke-referens"-sekvens.

Njuta!

Inläggsnavigering
Tidigare
Föregående inlägg:Bindningsställen för transkriptionsfaktorer i ensemble
Nästa
Nästa inlägg:BLAST-underhåll – 22 maj

