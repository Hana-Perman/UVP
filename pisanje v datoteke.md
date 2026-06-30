Načini kako lahko pišemo v datoteke:
```print(txt_vrstica, file=txt, end='')```
```iz.write(groznja.upper().replace(".", "!"))```

``` 
def prepisi_in_zagrozi(vhod, izhod): 
	with open(vhod, 'r', encoding='utf-8') as v: 
	groznja = v.read() with open(izhod, 'w', encoding='utf-8') as iz: 
		iz.write(groznja.upper().replace(".", "!"))
```

```
def groznje_z_dovolj_klicaji(sez): 
	prave_groznje = [] 
	for datoteka in sez: 
	with open(datoteka, "r", encoding='utf-8') as dat: 
		besedilo = dat.read() 
		if besedilo.count("!") >= 3: 
			prave_groznje.append(datoteka) 
	return prave_groznje 
```

``` 
def koliko(niz, datoteka): 
	imena = niz.split(',') 
	brez_ponovitev = [] 
	for ime in imena: 
		if ime not in brez_ponovitev: 
		brez_ponovitev.append(ime) 
	with open(datoteka, 'w', encoding='utf-8') as f: 
		for ime in brez_ponovitev: 
			print(ime, imena.count(ime), file=f)
```

``` 
def koliko_iz_datoteke(vhodna, izhodna): 
	vrstice = [] # Seznam vseh vrstic v datoteki vhodna 
	with open(vhodna, encoding='utf-8') as f: 
	for vrstica in f: vrstice.append(vrstica.strip()) # Odstranimo '\n' s konca vrstice 
	imena = ','.join(vrstice) # Niz z vsemi imeni iz datoteke koliko(imena, izhodna)
```

``` 
def koliko_urejen(vhodna, izhodna): 
	with open(vhodna, "r", encoding="utf-8") as f:niz=f.read().strip().replace("\n", ",") 
	seznam_imen = niz.split(",") 
	seznam_razlicnih=[] 
	for i in seznam_imen: 
		if i not in seznam_razlicnih: 
			seznam_razlicnih.append(i) 
			seznam_parov=[] 
			for oseba in seznam_razlicnih: 
				st= kolikokrat_se_pojavi(niz, oseba) 
				seznam_parov.append((-st, oseba)) 
				seznam_parov.sort() 
	with open(izhodna, "w", encoding="utf-8") as f : 
	for st, oseba in seznam_parov: 
		print(oseba, -st, file=f) 
```

```
def najpogostejse_besede(vhod, st_besed, izhod): 
	besede = {} dat = open(vhod) for vrstica in dat: 
	besede_v_vrstici = vrstica.split(" ") 
	for beseda in besede_v_vrstici: 
	beseda = beseda.replace(",", "") 
	beseda = beseda.replace("\n", "") 
	beseda = beseda.replace(".", "") 
	beseda = beseda.replace("?", "") 
	beseda = beseda.replace("!", "") 
	beseda = beseda.replace(":", "") 
	beseda = beseda.replace(";", "") 
	beseda = beseda.replace("-", "") 
	if beseda == "": 
		continue beseda = beseda.lower() 
	if beseda not in besede: 
		besede[beseda] = 1 else: besede[beseda] += 1 dat.close() 
	return besede 
```

Primer, ki uporablja print

```
def tabela(ime_vhodne, ime_izhodne): 
with open(ime_vhodne, encoding='utf-8') as vhodna: 
	with open(ime_izhodne, 'w', encoding='utf-8') as izhodna: 
	print('<table>', file=izhodna) 
	for vrstica in vhodna: 
		print(' <tr>', file=izhodna) 
		podatki = vrstica.strip().split(',') 
		for podatek in podatki: 
			print(' <td>' + podatek + '</td>', file=izhodna) 
			print(' </tr>', file=izhodna) 
			print('</table>', file=izhodna) 
```

``` ```

``` ```
