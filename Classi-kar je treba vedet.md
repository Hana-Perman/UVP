# primer 1
``` 
class Naseljenec: 
	def __init__(self, ime): 
		self.ime = ime self.dobrine = [] 
		self.rop = {} 
	def __str__(self): 
		return f"Naseljenec_ka {self.ime}" 
	def __repr__(self): 
		return f"Naseljenec('{self.ime}')"
```
```
def ropa(self, stevilo, niz): 
	if stevilo in self.rop: 
		self.rop[stevilo].append(niz) 
	else: self.rop[stevilo] = [niz] 
	
def usoda(self,stevilo): 
	if stevilo in self.rop: 
	self.dobrine += (self.rop[stevilo]) 
	return self.rop[stevilo] else: return []
```

# primer 2
```
class Oseba: 
	def __init__(self, ime, priimek, vzdevek=None): 
		self.ime = ime 
		self.priimek = priimek 
		self.vzdevek = vzdevek 
		
	def __eq__(self, other): 
		return (self.ime, self.priimek, self.vzdevek) == (other.ime, other.priimek, other.vzdevek) 
		
	def __repr__(self): 
		return f"Oseba({repr(self.ime)}, {repr(self.priimek)}, vzdevek={repr(self.vzdevek)})" 
	def __str__(self): 
	if self.vzdevek is not None: 
		return f'{self.ime} "{self.vzdevek}" {self.priimek}' 
	else: 
		return f'{self.ime} {self.priimek}'

```

```
class Imenik: 
	def __init__(self): 
		self.imenik = {} 
		
	def dodaj(self,stevilka, oseba): 
		if ((stevilka[0]== '+' and stevilka[1:].isnumeric()) or (stevilka.isnumeric())) and isinstance(oseba, Oseba): 
		self.imenik[stevilka] = oseba
```

```
def klice(self,stevilka): 
	if stevilka not in self.imenik: 
		return f"Kliče: neznana številka" 
	else: 
		return f"Kliče: {self.imenik[stevilka]}"

```
