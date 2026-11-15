# Dioda Zenera
Dioda półprzewodnikowa spolaryzowana zaporowo (zamontowana odwrotnie niż zwykle), pracująca w obszarze przebicia (podane napięcie jest równe lub większe od napięcia przebicia), może być wykorzystana jako źródło fizycznego szumu. W szczególności przebicie lawinowe (gdy napięcie jest odpowiednio ustawione zgodnie z charakterystyką danej diody) generuje szum, który po odpowiednim wzmocnieniu i przetworzeniu na sygnał cyfrowy może posłużyć do generowania liczb prawdziwie losowych (TRNG).

Aby rozkład jedynek i zer był równy powinien zostać zastosowany [ekstraktor Von Neumanna](https://prefetch.eu/know/concept/von-neumann-extractor/)

# Projekty z diodami Zenera
[Wątek z forum elektroda](https://www.elektroda.pl/rtvforum/topic4113303-30.html)

[Propozycja generatora](https://wiki.cryptech.is/NoisyDiode/)

[Inna propozycja generatora](https://elportal.pl/projekty/audio-wideo/882-prosty-tani-generator-szumu-bialego)

[Kolejna propozycja (na stronie 118)](https://www.analog.com/media/en/technical-documentation/application-notes/an87f.pdf)

# ESP32
Według tego [linku](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/random.html) możliwe jest tworzenie TRNG za pomocą ESP32.

# Uwagi
Zanim jakiś generator zostanie wykorzystany w docelowym produkcie powinien zostać przetestowany pod kątem entropii i innych wskaźników probabilistycznych. Dlatego sugeruję najpierw przygotowanie środowiska testowego dla generatorów z testami które nas interesują, a później przystąpienie do implementacji wybranych generatorów, ich testów i wybrania najlepszego.

https://csrc.nist.gov/pubs/sp/800/90/b/final

https://www.random.org/analysis/

https://github.com/stevenang/randomness_testsuite/tree/master

https://www.aegissemi.com/post/understanding-trng-nist-standards-a-complete-guide-to-the-15-statistical-tests-for-true-random-numb

https://github.com/rurban/dieharder?tab=readme-ov-file