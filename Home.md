# Εφαρμογή δρομολογίων - θέσεων λεωφορείων

Δημιουργοί: Σιτήστας Κωνσταντίνος Κυριάκος, Χαλαντζούκας Φοίβος

## Οδηγίες εγκατάστασης - εκτέλεσης:

1. Εγκατάσταση του [Docker](https://www.docker.com/get-started/)
1. `docker pull konsitistas/bus_arrivals_application`
1. `docker run -ti -p 8085:8085 konsitistas/bus_arrivals_application`

## Δεδομένα εφαρμογής

Τα δεδομένα που χρησιμοποιεί η εφαρμογή προέρχονται από το [Bus Open Data Service (BODS)](https://data.bus-data.dft.gov.uk/), και ακολουθούν το πρότυπο [TransXChange](https://pti.org.uk/system/files/files/TransXChange_UK_PTI_Profile_v1.1.A.pdf). Ορισμένες βασικές έννοιες που χρησιμοποιούνται στον κώδικα είναι οι εξής:
1. Vehicle Journey: Έχει την έννοια ενός δρομολογίου, και περιλαμβάνει όλες τις πληροφορίες σχετικά με αυτό (Όνομα γραμμής, μέρες λειτουργίας, διαδρομή κλπ)
1. Departure Time: Ώρα αναχώρησης ενός δρομολογίου
1. Annotated Stop Point: Στάση
1. Journey Pattern: Ορίζει τη διαδρομή ενός δρομολογίου και περιλαμβάνεται (ως αναφορά) στο Vehicle Journey. Αποτελείται από 1 ή περισσότερα Journey Pattern Sections
1. Journey Pattern Section: Αλληλουχία στάσεων, με τη σειρά με την οποία τα διαπερνά η γραμμή που περιλαμβάνει το σχετικό section 
