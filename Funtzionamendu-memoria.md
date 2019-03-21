# FUNTZIONAMENTU MEMORIA
Atal honetan, proiektua nola egin dugun zehaztasunez azalduko dugu. Hainbat ataletan sailkatuko dugu txukunagoa egiteko.
 
## 3.1 Alternatibak
Proiektua aurkeztu zigutenean, lehenbizi, proiektua nola egin genezakegun interneten begiratu genuen.
Hasieran, sonometro bat nola eraikitzea erakusten ziguten webguneetara sartu ginen, baina arduinoko audio sentsoreak ez zuen guk behar genuen audioko rangoa hartzen. 
Beraz bi alternatiba nagusi sortu ziren:
### 3.1.1. Sonometroa arduinarekin eraikitzea:

KY-038 audio sensorea erabiliz, seinalea arduinora bidaliko du. Audio sensorea rango murriztua duenez, ez zigun balio eta gainera, ez zen zehatza.
<p align="center">
  <img width="360" height="200" src="https://github.com/elektronikadonboscojulen/Sonometroa/blob/master/Arduino%201.JPG">
</p>


### 3.1.2. Sonometro bat erosi:
Sonometro bat erosi eta seinalea arduinora eraman. Sonometro profesional bat denez, askoz zehatzagoa da. Gure proiektuan zehaztasun osoa nahi dugunez, sonometro profesional bat erostea aukeratu genuen. Horrela, sonometroa dezibelioak neurtuko ditu. Aukera hau oso garestia da sonometro profesionalak diru asko balio dutelako, baina prototipo bat denez alternatiba hau aukeratu dugu proiektua egiteko.
Guk aukeratutako sonometroa:
<p align="center">
  <img width="160" height="200" src="https://github.com/elektronikadonboscojulen/Sonometroa/blob/master/Arduino%202.JPG">
</p>

## 3.2 Proteus eskemak
Alternatiba aukeratuta, proiektua nola egin zitekeen pentsatu genuen, eta lehenbizi bonbilen proteusa egitea aukeratu genuen.
Ze bonbila jarri behar genuen erabaki genuen. Argi asko eman behar zuela erabaki genuen, proiektua jangela baterako egokia zela erabaki genuelako, eta jangelan bonbilak piztu direla ikusteko argi asko eman behar zutelako.

Behin bonbilak erosita,14 bonbila jartzea erabiki genuen. Arduinon, 0-50 arte berdea izango da, 50-90 arte horia eta 90-140 harte gorria. Balio hauek arduino programa egiteko erabili ditugu. Arduino mega bat erabili dugu proiektua egiteko, irteera asko genituelako eta arduino unorekin ezin genuelako egin irteera gutxi dituelako.
Bonbilen eskema hurrengo hau da.
<p align="center">
  <img width="500" height="350" src="https://github.com/elektronikadonboscojulen/Sonometroa/blob/master/Ledak%20proteus.JPG">
</p>
Ondoren, 4 displeyen proteusa egin genuen. Horretarako, zein tamainatakoa izan behar zuen erabaki eta handiak izan behar zutela erabaki genuen. Klaseko lau display handi hartu genituen. 4 display jarri ditugu arriskutsua den zarata dagoenean zarata horretan zenbat denbora egon gaitezen gehienez jakiteko. Displayak, atzerazko kontaketa egiteko, arduinoa programatuko dugu. Displayak, 8 segmentukoak dira. 
Hasieran hurrengo argazkiko eskema egin genuen:
<p align="center">
  <img width="560" height="200" src="https://github.com/elektronikadonboscojulen/Sonometroa/blob/master/Display%20proteus.JPG">
</p>
Ikusten deneez, displayen segmentu bakoitzeko pin bat jarri dugu eta transistorearen emisorera doaz. Transistorearen basetik erresistentzia bat eta beste pin bat jarri dugu. Eta kolektoreak, eskemaren positibora doaz.
Baina kable asko behar genuela konturatu ginen eta ez zen txukuna geratuko. Beraz PCBa egitean, zuzenean displeya plakaren azpian jarri genuen.

Ondoren, gure proiektua alimentatu behar genuela konturatu ginen. Horretarako hiru elikatze iturri behar genituen. Arduinoa alimentatzeko bost voltio, hamalau bonbilentzako hamabi voltio eta displayak alimentatzeko bederatzi voltio behar genituen.
Horretarako, eskema bat egin genuen, hiru aldiz inprimatu eta bakoitzan reguladore desberdinak jarri. 7805 (5 voltio irteeran izateko), 7809 (9 voltio irteeran izateko) eta 7812 (12 voltio izateko irteeran). Eskemaren hasieran, diodo zubi bat jarri dugu, hau, lau diodo jarraian jartzea da eta korronte alterno bat zuzena bihurtzeko jartzen da.
<p align="center">
  <img width="500" height="250" src="https://github.com/elektronikadonboscojulen/Sonometroa/blob/master/Alimentazioa.JPG">
</p>
Eskema horren hasieran, transformadore bat jarriko dugu entxufeak ematen digun 230 voltioak 20 voltioetara jeisteko.

## 3.3.   PCBen diseinua
Eskemak egin ondoren, eskemaren PCBak diseinatu genituen ondoren imprimatzeko. PCBa bukatuta zegoenean, Circuit Cam programa erabili dugu artxiboak deskargatzeko eta LPKF makinan eskemak imprimatzeko.
Argazki hau, 14 bonbilen PCBaren diseinua da. 
<p align="center">
  <img width="500" height="350" src="https://github.com/elektronikadonboscojulen/Sonometroa/blob/master/Ledak%20PCB.JPG">
</p>
Bukatu genuenean, lehen esan bezala, Circuit Cam programan sartu genuen eta ondoren LPKF plaka inprimagailuan inprimatu genuen. Alde batetik inprimatu genuen beste aldean konponente elektronikoak jartzeko. 
Ondoren, displeyen PCBa diseinatu genuen. 

## 3.4.	Hardwarea
Eskemak eta arduinoko programa egin ondoren, proiektuaren txasisa egin genuen. Ze materialez egitea pentsatzean, metalezko xaflez egitea erabaki genuen. Metalezko kaxa handi bat egiten hasi ginen, displayak oso handiak zirelako eta bestela sartzen ez zirelako. Gainera, 14 bonbilak fila batean jarri behar genituen eta kaixa oso luzea izan behar zuen.
Bonbilak kolore desberdinekoak izateko, metakrilatozko hiru xafla moztu genituen ondo neurtuta. Xaflak, berdea horia eta gorriak ziren eta kaixan mozketa bat egin genuen bonbilak ikusteko eta gainean hiru xaflak segidan jarri genituen. 
Gainera, kaixa barruan entxufe bat jarri genuen sonometroa alimentatzeko.

<p align="center">
  <img width="500" height="350" src="https://github.com/elektronikadonboscojulen/Sonometroa/blob/master/Kaixa.JPG">
</p>

## 3.5 Martxan jartzea
Lehenbizi, arduinoa programatu genuen. Probak egin genituen eta funtzionatzean, plakak txasisean lotu eta kableatu genituen.
Funtzionatzean, bonbilak eta displayak pegatu genituen.
Ondoren, zarata egingo dugu eta sonometroa begiratuko dugu bonbilekin konparatzeko. Zarata asko egitean bonbila gorri bat pizten bada, ondo dagoela esan nahi du eta zarata gutxi dagoenean led berde bat pizten bada berriz ondo dagoela konprobatuko dugu. 
Gainera, arduinoak hartzen dituen datuak konprobatuko ditugu.




