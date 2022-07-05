## Πληροφορίες για τις βασικές συναρτήσεις του project:
```python
return_line_data(id, line_name)
```
Επιστρέφει το όνομα του αρχείου xml που περιέχει τα δεδομένα της γραμμής `line_name` στο dataset με το συγκεκριμένο `id`.
```python
getDeps(day, line_name, dom)
```
Επιστρέφει μια λίστα, όπου πρώτο στοιχείο της είναι μια λίστα με τις ώρες των δρομολογίων της γραμμής `line_name` για την μέρα `day`, και δεύτερο στοιχείο της είναι ένα λεξικό που έχει ως keys τις ώρες των παραπάνω δρομολογίων, και ως values τη διαδρομή (Journey Pattern) που ακολουθούν. Τα στοιχεία αυτά αντλούνται από το xml αρχείο που έχει γίνει parse ως `dom`.
```python
getStops(dom)
```
Επιστρέφει ένα λεξικό με keys τα ids των στάσεων που περιλαμβάνονται στο `dom`, και values τα κανονικά ονόματα αυτών.
```python
getJPSD(dom)
```
Επιστρέφει ένα λεξικό με keys τα ids των Journey Pattern Sections του αρχείου `dom`, και values τις στάσεις που περιλαμβάνει κάθε section, με τη μορφή λίστας.
```python
getJP(dom)
```
Επιστρέφει ένα λεξικό με keys τα ids των Journey Patterns του αρχείου `dom`, και values τα Journey Pattern Sections που περιλαμβάνει κάθε Pattern, με τη μορφή λίστας.
```python
getStopsOfDept(stopsDict, JPSD, journeyPatterns, journeyPerDeparture, departure)
```
Επιστρέφει μια λίστα με τα ονόματα των στάσεων που περιλαμβάνει το δρομολόγιο με ώρα αναχώρησης `departure`.
```python
plotLiveData(latList, lonList, addresses)
```
Επιστρέφει μια γραφική παράσταση, όπου αποτυπώνονται οι τοποθεσίες που είναι αποθηκευμένες στις λίστες `latList`, `lonList`, `addresses`. Οι 2 πρώτες λίστες περιλαμβάνουν τις συντεταγμένες κάθε τοποθεσίας (Latitude και Longitude αντίστοιχα), και η τελευταία τη διεύθυνση που αντιστοιχεί στις συντεταγμένες αυτές με τη χρήση reverse geocoding.
```python
getLiveData(lineOperator, line_name, livedom)
```
Επιστρέφει μια λίστα που αποτελείται από τις 3 υπολίστες `latList`, `lonList`, `addresses`, που αναφέρονται παραπάνω. Τα στοιχεία αυτά αντλούνται από το αρχείο xml που γίνεται parse ως `livedom`, και αφορούν τη γραμμή `line_name` της εταιρείας με κωδική ονομασία `lineOperator`.
```python
downloadLiveData(liveid,API_KEY)
```
Επιστρέφει το xml αρχείο με το dataset των live δεδομένων με id ίσο με `liveid`, αφού πρώτα το κάνει parse.
