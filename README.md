# Fodboldtur
Husk at downloade [betalinger.pk](betalinger.pk) på Studieminus.dk under opgaven "Fodboldtur" for at køre dette program.

Flowcharts af den originale kode for fodboldtur:
![fodboldtur.jpg](Flowcharts/fodboldtur.jpg)
![fodboldtur_Menu.jpg](Flowcharts/fodboldtur_Menu.jpg)


Flowcharts af den forbedret kode for fodboldtur:
![Forbedret_fodboldtur.jpg](Flowcharts/Forbedret_fodboldtur.jpg)
![Forbedret_fodboldtur_nulstil_og_print_liste.jpg](Flowcharts/Forbedret_fodboldtur_nulstil_og_print_liste.jpg)

# **GUI**

Kilde:

Tkinter

https://docs.python.org/3/library/tkinter.html
https://docs.python.org/3/library/tkinter.ttk.html

Startskærm - tk.Tk() (måske ttk.Progressbar til indbetaling)

Knapper - ttk.Button

Liste - ttk.Treeview

Indtast af værdier - ttk.Entry

Dropdown menu - ttk.Combobox




GUI Layout og flowchart:
![GUI Layout.jpg](Flowcharts/GUI%20Layout.jpg)
![GUI Flowchart.jpg](Flowcharts/GUI%20Flowchart.jpg)



Fejl:

Hvis man skriver alt andet end fra 1-5 i "Indtast dit valg" lukker programmet. (FISKET! Nu står der "Invalid input" i stedet og menuen startes igen).

Indtastning af bogstaver/ord i beløb crasher programmet.

Derudover kan man skrive negative værdier i beløb som ikke giver mening. (Begge fisket ovenover med anvendelse af Try/Except).

Hvis man klikker "Nulstil betaling" fjerner den ikke nye medlemmer.
