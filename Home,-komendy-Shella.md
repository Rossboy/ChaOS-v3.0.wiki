# Welcome to the ChaOS-v3.0 wiki! 

Komendy Shella:
help	Wyświetla listę komend	main_loop::help()
close	Kończy pracę systemu	bez metody() warunek sprawdzany w głównej pętli while metody main_loop::run()
cf [nazwa] [typ(plik/folder)]	Tworzy plik/folder	ChaOS_filesystem::create("File1", ChaOS_filesystem::type::file)
rf [nazwa]	Usuwa plik/folder	ChaOS_filesystem::remove("File1")
ld	Wypisuje zawartość aktualnego folderu	ChaOS_filesystem::listDirectory()
cd [nazwa]	Przechodzi do podanego folderu (niższego w hierarchii), który znajduje się w aktualnym folderze	ChaOS_filesystem::changeDirectory("Dir2")
rd	Przechodzi do folderu ROOT	ChaOS_filesystem::rootDirectory()
bd	Wraca do folderu poprzedniego w hierarchii	ChaOS_filesystem::backDirectory()
ren [nazwa1] [nazwa2]	Zmienia nazwę podanego pliku/folderu na podaną nazwę	ChaOS_filesystem::rename()
of [nazwa]	Otwiera plik(plik jest dostepny jako file* ChaOS_filesystem::currentFile)	ChaOS_filesystem::openFile("File1")
sf	Zapisuje otwarty plik	ChaOS_filesystem::saveFile()
clf	Zamyka otwarty plik	ChaOS_filesystem::closeFile()
pds	Wyświetla statystyki dysku	ChaOS_filesystem::printDiskStats()
pdss [nr_sektora]	Wyświetla zawartość sektora	ChaOS_filesystem::printSector(2)
read	Wyświetla zawartość pliku	ChaOS_filesystem::read()
write [tekst]	Zapisuje tekst do pliku	ChaOS_filesystem::write()
cp [nazwa_pliku] [nr_grupy]	Tworzy proces	ProcessManager::createProcess()
kp [numer]	Zabija proces	ProcessManager::killProcess()
dap	Wyświetla wszystkie procesy(blok kontrolny)	ProcessManager::displayAllProcesses()
dwp	Wyświetla oczekujące procesy	ProcessManager::displayWaitingProcesses()
drp	Wyświetla gotowe procesy	ProcessManager::displayReadyProcesses()
mem [proces] -r	Wypisze strony procesu które są tylko w ramkach RAM	MemoryManager::printPCBframes(PCB * pcb, bool onlyInRam = true);
mem [proces] -a	Wypisze wszystkie ramki które są okupowane przez proces w RAM i wszystkie ramki które są okupowane przez proces w pliku wymiany	MemoryManager::printPCBframes(PCB * pcb, bool onlyInRam = false);
mem	Wyświetla RAM	MemoryManager::printMemoryContent()
sms	Wyświetla listę wszystkich wiadomości	SMS::wyswietlSMS()
 go 	Wykonuje kolejny rozkaz z pliku z aktywnego procesu(ProcessManager wywołuje Interpreter)	ProcessManager::go_method()
