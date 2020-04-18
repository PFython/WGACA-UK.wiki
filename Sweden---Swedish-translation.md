Add content ...

### A pseudo interpretation of the structure of the Address_Data_UK Dictionary for addresses
 
`
{ 
	"Country":{
		"Bourough 1, City 1" :{
			"SubArea 1 B1C1": [
				"Adress 1",
				"Adress 2",
				"Adress 3"
			 ],
			 "SubArea 2 B1C1": [
				"Adress 4",
				"Adress 5",
				"Adress 6"
			 ]
			},
		"Bourough 2, City 1" :{
			"SubArea 1 B2C1": [
				"Adress 7",
				"Adress 8",
				"Adress 9"
			 ],
			 "SubArea 2 B2C1": [
				"Adress 10",
				"Adress 11",
				"Adress 12"
			 ]
			},
		"Bourough 1, City 2" :{
			"SubArea 1 B1C2": [
				"Adress 13",
				"Adress 14",
				"Adress 15"
			 ],
			 "SubArea 2 B1C2": [
				"Adress 16",
				"Adress 17",
				"Adress 18"
			 ]		 
			}
		}
}`

### A similar structure for Swedish Dictionary for addresses Address_Data_SE

`
{ 
	'Sweden':{
		'Kommun 1, Landsting 1' :{
			'Kommundel 1 K1L1': [
				'Adress 1',
				'Adress 2',
				'Adress 3'
			 ],
			 'Kommundel 2 K1L1': [
				'Adress 4',
				'Adress 5',
				'Adress 6'
			 ]
			},
		'Kommun 2, Landsting 1' :{
			'Kommundel 1 K2L1': [
				'Adress 7',
				'Adress 8',
				'Adress 9'
			 ],
			 'Kommundel 2 K2L1': [
				'Adress 10',
				'Adress 11',
				'Adress 12'
			 ]
			},
		'Kommun 1, Landsting 2' :{
			'Kommundel 1 K1L2': [
				'Adress 13',
				'Adress 14',
				'Adress 15'
			 ],
			 'Kommundel 2 K1L2': [
				'Adress 16',
				'Adress 17',
				'Adress 18'
			 ]		 
			}
		}
}
`

## Sweden Address, Postal Code issues
There are 290 municipalities (kommuner) and 21 regions (regioner) in Sweden.

Sharing my summary of the issues regarding the way "Kommuner" , "Län" , "Landsting ", "Regioner" and "Postkoder" is handled in Sweden - or rather lack of Open Data, Open APIs that are really useful for all developer ecosystems. I am in the process right now of merging and preparing data sets, structure and APIs for some applications. Please comment and share your oppinions and proposals for next step.
We need as a community to fix this together. I have posted this problem description, its potential solution and how I "solved" it just now at [iDare integration Community](https://community.idare.se/) as well for others to comment.

### Slow and expensive Postal Code service by the agency
Weekly delivery - 52 deliveries / year - 64 900 SEK
Monthly delivery - 12 deliveries / year - 29 900 SEK
Quarterly delivery - 4 deliveries / year - 13 900 SEK
Annual delivery - 1 delivery / year - 4 900 SEK
Purchase of single file - 4 900 SEK

There has been several efforts to create "similar" services but they have not managed to keep their services cost effective. All companies make their own solution and handles this very differently.

### [My solution in Python fixing Swedish kommuner and regioner data](https://drive.google.com/open?id=1ykLYINtXUdYXXXtI9q4SwyhCL1_8DHlQ)

The above solution takes 2 Excel spreadsheet from the Agency and fixes them, merges them in the new updated vocabulary of naming kommuner and regioner.

[New_merged_fixed_kommuner_regioner_Sweden](https://drive.google.com/open?id=1wn5TjdInNbOlVlSG5zhMkkyiZ3GIUG8F)

Next step is to fix - Address level details per subarea in the kommuner - all of the logistics is using postal codes and coordinates.


The postal codes is not easily mapped to areas - same street can have different post code numbering.

There are actual streets that exists even in different "Kommuner", "Regioner" by spanning the area borders
## Postal codes

At present, there are approximately 17,000 postcodes in Sweden.
The Swedish postal code system is managed by Postnord on behalf of the Swedish Post and Telecom Agency.

The Swedish postal code system is based on a five-digit number combination divided into two groups with three and two digits, respectively. The principle of numbering is that the lower a zip code is, the further south the town lies. Excluded from the principle are postcodes beginning with the number 1, which represents the Stockholm area. The postal resorts are divided into two, three and five positions depending on the size of the town. Larger locations are two-position varieties, really small five-position varieties and other three-position varieties.

Previously, the recommendation was to write two spaces between postal code and city, and that the postal city should be written in capital letters. This is due to limitations in the mechanical sorting. These recommendations are now removed. 

123 45 - 5 digits in a Swedish postalcode
Sometimes with a space between 3rd and 4th digit. This is getting gradually simplified to not have spaces

### 2-digit postcode system

12x xx - the first 2 digits are a "postort" 

xx3 xx - the 3rd digit is "the form for delivery"

xxx 45 - the 4th and 5th digit is the "geografic area"

### 3-digit postcode system

123 xx - the first 3 digits are "geographical area" for a "postort" ( this used to be the post terminal )

xxx 4x - the 4th digit is "the form for delivery"

xxx x5 - the 5th digit is the "geografic area"

There are some exceptions ... all is not covered here

Stockholm, Göteborg, Malmö has received more and separated companyaddresses from other addresses

10x xx - Ex Stockholm "Box- och företagsadresser"

11x xx - Ex Stockholm "Gatuadresser"

### 5-digit postcode system 

 not that common - used at smaller areas very far and distant 

### A translation of the Unit_Data_UK to Swedish Unit_Data_SE
`units = """gram
kilogram
milliliter
centiliter
liter
påsar (liten)
påsar (mellan)
påsar (stor)
flaskor (liten)
flaskor (mellan)
flaskor (stor)
lådor (liten)
lådor (mellan)
lådor (stor)
burkar (liten)
burkar (mellan)
burkar (stor)
objekt (liten)
objekt (mellan)
objekt (stor)
glasburkar (liten)
glasburkar (mellan)
glasburkar (stor)
paket (liten)
paket (mellan)
paket (stor)
plåtburkar (liten)
plåtburkar (mellan)
plåtburkar (stor)"""
`


### A translation of the Product_Data_UK to Swedish Product_Data_SE

`
products =  """Barnartiklar | Board Games / Puzzles
Barnartiklar | Övningsböcker
Barnartiklar | Papper, linjerat
Barnartiklar | Papper, vanligt
Barnartiklar | Pennor - stift
Barnartiklar | Pennor
Barnartiklar | Sagoböcker
Barnartiklar | Studiehandböcker / Revisionshjälpmedel / Flash-kort
Barnartiklar | Leksaker
Drycker | Kolsyrad | Citrussmaker
Drycker | Kolsyrad | Coca Cola / Pepsi
Drycker | Kolsyrad | Energy / Sport
Drycker | Kolsyrad | Ginger Beer / Ale
Drycker | Kaffe | Kaffebönor
Drycker | Kaffe | Bryggkaffe
Drycker | Kaffe | Snabbkaffe
Drycker | Fruktjuice | Äppeljuice
Drycker | Fruktjuice | Apelsinjuice
Drycker | Fruktjuice | Andra smaker
Drycker | Mjölk | Kokos / Soya etc.
Drycker | Mjölk | Smaksatt mjölk
Drycker | Te | Örtte / Fruktte
Drycker | Te | Tepåsar
Drycker | Vatten | Mineralvatten (kolsyrad)
Drycker | Vatten | Mineralvatten (utan kolsyra)
Livsmedel | Barnmat & Dryck | Barnmat, 10 månader och över
Livsmedel | Barnmat & Dryck | Barnmat, 12 månader och över
Livsmedel | Barnmat & Dryck | Barnmat, 4 månader och över
Livsmedel | Barnmat & Dryck | Barnmat, 7 månader och över
Livsmedel | Barnmat & Dryck | Barnmat, Efterrätt
Livsmedel | Barnmat & Dryck | Välling, Nyfödd
Livsmedel | Barnmat & Dryck | Välling, Under 1 år
Livsmedel | Barnmat & Dryck | Välling, Över 1 år
Livsmedel | Bakning | Bakpulver
Livsmedel | Bakning | Bikarbonat
Livsmedel | Bakning | Majsmjöl
Livsmedel | Bakning | Lemon / Lime Juice
Livsmedel | Bakning | Vetemjöl
Livsmedel | Bakning | Självjäsande mjöl
Livsmedel | Bakning | Stark brödmjöl
Livsmedel | Bakning | Socker
Livsmedel | Bakning | Jäst
Livsmedel | Kryddor | Brun sås
Livsmedel | Kryddor | Stark sås
Livsmedel | Kryddor | Ketchup
Livsmedel | Kryddor | Majonnäs
Livsmedel | Kryddor | Senap
Livsmedel | Kryddor | Såjasås
Livsmedel | Kryddor | Vinäger
Livsmedel | Matlagningssås | Bolognese
Livsmedel | Matlagningssås | Chilli Con Carne
Livsmedel | Matlagningssås | Curry
Livsmedel | Matlagningssås | Pesto
Livsmedel | Matlagningssås | Sweet and Sour
Livsmedel | Mejeri | Ost, Annat
Livsmedel | Mejeri | Ost, Skivor
Livsmedel | Mejeri | Cream
Livsmedel | Mejeri | Hård ost t.ex. Cheddarost
Livsmedel | Mejeri | Glass
Livsmedel | Mejeri | Mjukost
Livsmedel | Mejeri | Yoghurt (smaksatt)
Livsmedel | Mejeri | Yoghurt (naturell)
Livsmedel | Frukt | Äpplen
Livsmedel | Frukt | Avocado
Livsmedel | Frukt | Bananer
Livsmedel | Frukt | Blåbär
Livsmedel | Frukt | Körsbär
Livsmedel | Frukt | Grapefrukt
Livsmedel | Frukt | Vindruvor
Livsmedel | Frukt | Kiwis
Livsmedel | Frukt | Citron/limefrukter 
Livsmedel | Frukt | Meloner
Livsmedel | Frukt | Nectariner
Livsmedel | Frukt | Apelsiner
Livsmedel | Frukt | Persikor
Livsmedel | Frukt | Päron
Livsmedel | Frukt | Plommon
Livsmedel | Frukt | Hallon
Livsmedel | Frukt | Jordgubbar
Livsmedel | Kött | Bacon
Livsmedel | Kött | Nötkött, Diced
Livsmedel | Kött | Nötkött, Halal
Livsmedel | Kött | Nötkött, Biffstek Rib
Livsmedel | Kött | Nötkött, Kosher
Livsmedel | Kött | Nötkött, Minced
Livsmedel | Kött | Nötkött, Steak
Livsmedel | Kött | Kyckling, Bröst
Livsmedel | Kött | Kyckling, Skivad
Livsmedel | Kött | Kyckling, Halal
Livsmedel | Kött | Kyckling, Kosher
Livsmedel | Kött | Kyckling, Lår
Livsmedel | Kött | Kyckling, Vingar
Livsmedel | Kött | Frankfurter korvar
Livsmedel | Kött | Skinka
Livsmedel | Kött | Lamm, Kotlett
Livsmedel | Kött | Lamm, Skivad
Livsmedel | Kött | Lamm, Halal
Livsmedel | Kött | Lamm, Biff
Livsmedel | Kött | Lamm, Kosher
Livsmedel | Kött | Lamm, Minced
Livsmedel | Kött | Fläsk, Korv
Livsmedel | Kött | Fläsk, Kotlett 
Livsmedel | Kött | Fläsk, Skivad
Livsmedel | Kött | Fläsk, Biff
Livsmedel | Färdigmat | Kinesisk
Livsmedel | Färdigmat | Kinesisk, Vegetarisk 
Livsmedel | Färdigmat | Indisk
Livsmedel | Färdigmat | Indisk, Vegetarisk
Livsmedel | Färdigmat | Kött / Fisk och Pasta t.ex. Spaghetti Bolognese
Livsmedel | Färdigmat | Kött / Fisk och ris t.ex. Chilli Con Carne
Livsmedel | Färdigmat | Kött / Fisksoppa
Livsmedel | Färdigmat | Kött Pizza
Livsmedel | Färdigmat | Ris och grönsaker
Livsmedel | Färdigmat | Thai
Livsmedel | Färdigmat | Thai, Vegetarisk
Livsmedel | Färdigmat | Vegetarisk soppa
Livsmedel | Färdigmat | Vegetarisk Pasta
Livsmedel | Färdigmat | Vegetarisk Pizza
Livsmedel | Smörgåspålägg | Choklad / Hasselnötscreme
Livsmedel | Smörgåspålägg | Sylt / Marmelad
Livsmedel | Smörgåspålägg | Marmite / Vegemite
Livsmedel | Smörgåspålägg | Jordnötssmör
Livsmedel | Fisk & Skaldjur | Torsk
Livsmedel | Fisk & Skaldjur | Fiskpinnar
Livsmedel | Fisk & Skaldjur | Kolja
Livsmedel | Fisk & Skaldjur | Makrill
Livsmedel | Fisk & Skaldjur | Spätta
Livsmedel | Fisk & Skaldjur | Seabass
Livsmedel | Fisk & Skaldjur | Räkor / Kräftor
Livsmedel | Fisk & Skaldjur | Tonfisk
Livsmedel | Fisk & Skaldjur | Sill
Livsmedel | Snacks | Kex
Livsmedel | Snacks | Kakor
Livsmedel | Snacks | Havregryn / Energy Bars
Livsmedel | Snacks | Choklad / konfektyr
Livsmedel | Snacks | Chips, kött smaksatt
Livsmedel | Snacks | Chips, vegetarisk smaksatt
Livsmedel | Snacks | Frukt / nötter
Livsmedel | Staples | Bagels
Livsmedel | Staples | Baked Beans
Livsmedel | Staples | Frukosflingor
Livsmedel | Staples | Gluten Free Bröd
Livsmedel | Staples | Gravy/Lager/Bouillon
Livsmedel | Staples | Örter
Livsmedel | Staples | Havre
Livsmedel | Staples | Oliv/Solros/Raps/Vegetabilisk Olja
Livsmedel | Staples | Pasta
Livsmedel | Staples | Peppar
Livsmedel | Staples | Pitabröd
Livsmedel | Staples | Ris
Livsmedel | Staples | Salt
Livsmedel | Staples | Kryddor
Livsmedel | Staples | Tortilla Wrap
Livsmedel | Grönsaker | Sparris
Livsmedel | Grönsaker | Aubergine
Livsmedel | Grönsaker | Broccoli
Livsmedel | Grönsaker | Morötter
Livsmedel | Grönsaker | Blomkål
Livsmedel | Grönsaker | Selleri
Livsmedel | Grönsaker | Zucchini
Livsmedel | Grönsaker | Gurkor
Livsmedel | Grönsaker | Grönsallad
Livsmedel | Grönsaker | Mix Veg
Livsmedel | Grönsaker | Svamp
Livsmedel | Grönsaker | Lök
Livsmedel | Grönsaker | Ärtor
Livsmedel | Grönsaker | Chillipeppar
Livsmedel | Grönsaker | Potatis
Livsmedel | Grönsaker | Spenat
Livsmedel | Grönsaker | Squash
Livsmedel | Grönsaker | Sötmajs
Livsmedel | Grönsaker | Tomater
Hygien | Antiperspirant / Deodorant
Hygien | Baby Lotion / Oil
Hygien | Baby Pull-ups
Hygien | Baby Wipes
Hygien | Bandages / Dressings
Hygien | Cotton Buds
Hygien | Cotton Wool
Hygien | Dental Floss
Hygien | Indigestion / Antacid
Hygien | Latex Gloves
Hygien | Lip Balm
Hygien | Moisturiser
Hygien | Munvatten
Hygien | Blöjor / 11kg till 22kg
Hygien | Blöjor / 13+ kg
Hygien | Blöjor / 2kg till 5kg
Hygien | Blöjor / 4kg till 9kg
Hygien | Blöjor / 7kg till 16kg
Hygien | Blöjpåsar
Hygien | Plåster
Hygien | Rakblad/hyvlar
Hygien | Shampoo / Conditioner
Hygien | Rakkräm / Gel
Hygien | Tvål / Dush Gel
Hygien | Tamponger / Sanitärhandukar
Hygien | Tandkräm
Hygien | Vitaminer / Supplement
Husgeråd | Luftfräschare
Husgeråd | Aluminium Foile
Husgeråd | Bakpapper
Husgeråd | Badrumsrengöring
Husgeråd | Blekmedel
Husgeråd | Diskmaskin tvål / tabletter
Husgeråd | Desinfektionsmedel
Husgeråd | Skäljmedel
Husgeråd | Soppåsar
Husgeråd | Fönsterputs
Husgeråd | Köksrengöring
Husgeråd | Moppar / Dammsuarpåsar
Husgeråd | Servetter
Husgeråd | Pappershandukar
Husgeråd | Plastfolie
Husgeråd | Sandwich / Fryspåsar
Husgeråd | Svampar / Skrubb
Husgeråd | Toalettrengörare
Husgeråd | Tvättpulver / Tvättmedel
Husgeråd | Diskmedel
Nödvändigheter | Mot diarré
Nödvändigheter | Antihistamin
Nödvändigheter | Antiseptisk kräm / spray
Nödvändigheter | Aspirin
Nödvändigheter | Batterier
Nödvändigheter | Bröd
Nödvändigheter | Smör / Margarin
Nödvändigheter | Ljus
Nödvändigheter | Förkylnings- / influensa- / bihåle-kurer
Nödvändigheter | Ansiktsmask
Nödvändigheter | Handdesinfektion
Nödvändigheter | Ibuprofen
Nödvändigheter | Tändstickor
Nödvändigheter | Mjölk
Nödvändigheter | Paracetamol
Nödvändigheter | Termometer
Nödvändigheter | Halstabletter
Nödvändigheter | Toalettpapper
Husdjur | Katt Livsmedel 
Husdjur | Katt Sand
Husdjur | Katt Snacks
Husdjur | Hund Livsmedel
Husdjur | Hund Avfallspåsar
Husdjur | Hund Snacks"""
`