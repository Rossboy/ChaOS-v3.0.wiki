# Welcome to the ChaOS-v3.0 wiki! 

Komendy Shella:
* **help**	                        Wyświetla listę komend
* **close**	                        Kończy pracę systemu
* **cf [nazwa] [typ(plik/folder)]**	Tworzy plik/folder
* **rf [nazwa]**	                Usuwa plik/folder
* **ls**	                        Wypisuje zawartość aktualnego folderu
* **cd [nazwa]**	                Przechodzi do podanego folderu (niższego w hierarchii), który znajduje się w aktualnym folderze
* **rd**	Przechodzi do folderu ROOT
* **bd**	Wraca do folderu poprzedniego w hierarchii
* **ren [nazwa1] [nazwa2]**	Zmienia nazwę podanego pliku/folderu na podaną nazwę
* **of [nazwa]**	Otwiera plik(plik jest dostepny jako file* ChaOS_filesystem::currentFile)
* **sf**	Zapisuje otwarty plik
* **clf**	Zamyka otwarty plik
* **pds**	   Wyświetla statystyki dysku
* **pdss [nr_sektora]**	Wyświetla zawartość sektora
* **read**	Wyświetla zawartość pliku
* **write [tekst]**	Zapisuje tekst do pliku
* **cp [nazwa_pliku] [nr_grupy]**	Tworzy proces
* **kp [numer]**	Zabija proces
* **dap**	Wyświetla wszystkie procesy(blok kontrolny)
* **dwp**	Wyświetla oczekujące procesy
* **drp**	Wyświetla gotowe procesy
* **mem [proces] -r**	Wypisze strony procesu które są tylko w ramkach RAM
* **mem [proces] -a**	Wypisze wszystkie ramki które są okupowane przez proces w RAM i pliku wymiany
* **mem**	Wyświetla RAM
* **sms**	Wyświetla listę wszystkich wiadomości
* **go** 	Wykonuje kolejny rozkaz z pliku z aktywnego procesu(ProcessManager wywołuje Interpreter)

