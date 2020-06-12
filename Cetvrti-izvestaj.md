Obradjene su finese oko globalnih promenljivih i tajmera.
Na pocetku animacije ne inicijalizuje se jedna prepreka (kao sto je bilo do sada, pre nego sto se pokrene animacija), vec sve koje bi trebalo da se vide u jednom trenutku.
Obradjena je funkcija kolizije izmedju prepreka i igraca. 
Igrac sada moze da se krece i kada udari u prepreku animacija prestaje sa radom, a u konzoli se ispisuje
"GAME OVER!".


EDIT:
Dodat je score igracu u zavisnosti od toga da li je prosao kroz prepreku, a nije udario u nju. 
Dodate su brzine igraca i prepreka. Brzina se povecava za odredjenu konstantu u zavisnosti od rezultata.
U callback funkciji on_keyboard je dodato da se pritiskom na r/R igrica restartuje.
Popravljen je opseg x koordinate igraca, da moze da se skloni u stranu ali da ne izadje sa ekrana.

Dodat je prikaz "GAME OVER! Press r/R to restart!" na ekranu, kada igrac udari u prepreku.
Igrac se vise ne iscrtava kao lopta vec poprima oblik zeca :rabbit:  :rabbit2: 
:smile: 

EDIT_2:
Postavljene su prepreke kroz koje igrac ne moze da prodje. Tako se sprecava da igrac stoji u mestu i da ostaje u igri. :space_invader: :video_game: 