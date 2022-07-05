## Πληροφορίες για τις βασικές συναρτήσεις του project:
```python
return_line_data(id, line_name)
```
Επιστρέφει το όνομα του αρχείου xml που περιέχει τα δεδομένα της γραμμής _line_name_ στο dataset με το συγκεκριμένο _id_.
```python
getDeps(day, line_name, dom)
```
Επιστρέφει μια λίστα, όπου πρώτο στοιχείο της είναι μια λίστα με τις ώρες των δρομολογίων της γραμμής _line_name_ για την μέρα _day_, και δεύτερο στοιχείο της είναι ένα λεξικό που έχει ως keys τις ώρες των παραπάνω δρομολογίων, και ως values τη διαδρομή (Journey Pattern) που ακολουθούν. Τα στοιχεία αυτά αντλούνται από το xml αρχείο που έχει γίνει parse ως _dom_.
```python
getStops(dom)
```
Επιστρέφει ένα λεξικό με keys τα ids των στάσεων που περιλαμβάνονται στο _dom_, και values τα κανονικά ονόματα αυτών.
```python
getJPSD(dom)
```
Επιστρέφει ένα λεξικό με keys τα ids των Journey Pattern Sections του αρχείου _dom_, και values τις στάσεις που περιλαμβάνει κάθε section, με τη μορφή λίστας.
```python
getJP(dom)
```
Επιστρέφει ένα λεξικό με keys τα ids των Journey Patterns του αρχείου _dom_, και values τα Journey Pattern Sections που περιλαμβάνει κάθε Pattern, με τη μορφή λίστας.
```python
getStopsOfDept(stopsDict, JPSD, journeyPatterns, journeyPerDeparture, departure)
```
Επιστρέφει μια λίστα με τα ονόματα των στάσεων που περιλαμβάνει το δρομολόγιο με ώρα αναχώρησης _departure_.
```python
plotLiveData(latList, lonList, addresses)
```
Επιστρέφει μια γραφική παράσταση, όπου αποτυπώνονται οι τοποθεσίες που είναι αποθηκευμένες στις λίστες _latList_, _lonList_, _addresses_. Οι 2 πρώτες λίστες περιλαμβάνουν τις συντεταγμένες κάθε τοποθεσίας (Latitude και Longitude αντίστοιχα), και η τελευταία τη διεύθυνση που αντιστοιχεί στις συντεταγμένες αυτές με τη χρήση reverse geocoding.
```python
getLiveData(lineOperator, line_name, livedom)
```
Επιστρέφει μια λίστα που αποτελείται από τις 3 υπολίστες _latList_, _lonList_, _addresses_, που αναφέρονται παραπάνω. Τα στοιχεία αυτά αντλούνται από το αρχείο xml που γίνεται parse ως _livedom_, και αφορούν τη γραμμή _line_name_ της εταιρείας με κωδική ονομασία _lineOperator_.
```python
downloadLiveData(liveid,API_KEY)
```
Επιστρέφει το xml αρχείο με το dataset των live δεδομένων με id ίσο με _liveid_, αφού πρώτα το κάνει parse.
