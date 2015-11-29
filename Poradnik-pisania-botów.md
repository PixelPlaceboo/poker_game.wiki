
> Odzy­waj się tyl­ko wte­dy, gdy wiesz, o co chodzi. 
> _Sokrates_

***

### Spis treści:

1. Jak napisać bota.
2. Credits.


***
## Rozdział pierwszy "Jak napisać bota"

 Firma _Pixel company_ oddaje do Twojej dyspozycji gotowy kod zapewniający możliwość gry w texas hold'em poker.
Wymaganiem wzięcia udziału w rozgrywce i otrzymania pozytywnej noty jest napisanie kodu, który będzie działał w środowisku gry, a nawet wygrywał. Na potrzeby tego poradnika skupimy się na pierwszym zagadnieniu - działaniu bota.
 Przejdźmy zatem zapytań które bot może skierować do gry. Klasa gracz wygląda następująco

![](https://i.gyazo.com/39bceb7533c604d8bba8dcd5e3b74384.png)


* funkcja `player::zobaczKarty` daje możliwość graczowi do wglądu na swoje własne karty, zwraca ona parę kart