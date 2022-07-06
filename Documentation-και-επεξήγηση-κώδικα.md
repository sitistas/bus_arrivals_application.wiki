## Πληροφορίες για τις βασικές συναρτήσεις του project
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

## Επεξήγηση κώδικα
```python
load_dotenv()
API_KEY = os.getenv('API_KEY')
```
Αφού φορτώσουμε το αρχείο `.env`, διαβάζουμε από αυτό το προσωπικό `API key` που έχουμε αποκτήσει δημιουργώντας λογαριασμό στη σελίδα του [BODS](https://data.bus-data.dft.gov.uk/). Το κλειδί αυτό χρησιμοποιείται για authentication όταν στέλνουμε αιτήματα στο αντίστοιχο API.
```python
id = int(input('Βάλε το Data ID: ') or 464)
line_name = input('Βάλε το όνομα της γραμμής: ')
if line_name == '':
    line_name = 'SP'
day = input('Διάλεξε μέρα: ')
if day not in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday', 'Today']:
    day = 'Monday'
if day == 'Today':
    today = datetime.datetime.now()
    day = today.strftime('%A')
liveid = int(input('Βάλε το Live Data ID: ') or 7865)
```
Ο χρήστης καλείται διαδοχικά να εισάγει το `id` του dataset των timetables το οποίο θέλει να διαβάσει, το όνομα της γραμμής `line_name` της οποίας θέλει τα δεδομένα, τη μέρα `day` για την οποία ενδιαφέρεται, αλλά και το id `liveid` του dataset με τις θέσεις λεωφορείων που αυτός επιθυμεί να κατεβάσει. Οι 4 αυτές είσοδοι έχουν προεπιλεγμένες τιμές `464`,`SP`,`Monday`,`7865` αντίστοιχα. Οι μέρες πρέπει να ξεκινούν με κεφαλαίο γράμμα (και τα υπόλοιπα μικρά) και τα ονόματα γραμμών πρέπει να είναι κεφαλαία (αν είναι γράμματα και όχι αριθμοί). Επίσης ως μέρα μπορεί να επιλεγεί η μέρα κατά την οποία εκτελείται ο κώδικας, δίνοντας ως μέρα τη λέξη `Today`.
```python
r = requests.get(
    'https://data.bus-data.dft.gov.uk/api/v1/dataset/{}/?api_key={}'.format(id, API_KEY))
url = r.json()['url']
lineOperator = r.json()['noc']
lineOperator = lineOperator[0]

# r1 = requests.get(url)
# open("data.zip", "wb").write(r1.content)

archive = zipfile.ZipFile('data.zip', 'r')
files = archive.namelist()
file_name = return_line_data(id, line_name)
with archive.open(file_name, "r") as fi:
    data = fi.read()

xml_fname = archive.extract(file_name)
dom = xml.dom.minidom.parse(xml_fname)
```
Χρησιμοποιώντας το `id` και το `API_KEY` που αποκτήσαμε παραπάνω, στέλνουμε ένα request για τη λήψη των timetables με id=`id`. Μετατρέποντας την απάντηση του request σε json, παίρνουμε το σύνδεσμο `url` λήψης των δεδομένων αυτών, καθώς και την κωδική ονομασία `lineOperator` της εταιρείας στην οποία ανήκει το dataset που κατεβάζουμε.
Με τον κώδικα που έχει γίνει comment out κατεβάζουμε τα timetables με το παραπάνω `url` και αποθηκεύουμε τα `.xml` αρχεία που αυτά περιλαμβάνουν σε ένα αρχείο με όνομα `data.zip`. Ο κώδικας αυτός έχει γίνει comment out διότι πλέον δεν έχουμε πρόσβαση μέσω του API στο dataset 464 το οποίο χρησιμοποιούσαμε, ενδεχομένως λόγω υπερβολικά πολλών calls μέσω του API. Έτσι, χρησιμοποιούμε πλέον ένα σταθερό dataset (με id 464) χωρίς να το κατεβάζουμε εκ νέου κάθε φορα.
Ακολούθως, διαβάζουμε το αρχέιο `.zip`, και εντοπίζουμε το αρχείο `xml` που περιέχει τις πληροφορίες για τη γραμμή που θέλουμε μέσω της συνάρτησης `return_line_data()`. Έπειτα, διαβάζουμε αυτό το `.xml` αρχείο και το κάνουμε parse ως `dom`.
```python
stopsDict = getStops(dom)
JPSD = getJPSD(dom)
journeyPatterns = getJP(dom)
[departureList, journeyPerDeparture] = getDeps(day, line_name, dom)
```
Με τις παραπάνω συναρτήσεις, αποθηκεύουμε τα δεδομένα του `dom` σε μια σειρά από λίστες και λεξικά. Το περιεχόμενο αυτών εξηγείται παραπάνω στο documentation των συναρτήσεων.
```python
print('Ώρες αναχώρησης')
for dep in departureList:
    print(dep)
deptTime = input('Διάλεξε ώρα αναχώρησης για να δεις τις στάσεις: ')
if deptTime not in departureList:
    print("Οι στάσεις του πρώτου δρομολογίου της ημέρας:")
    stopsList = getStopsOfDept(
        stopsDict, JPSD, journeyPatterns, journeyPerDeparture, departureList[0])
    print(stopsList)
else:
    print("Στάσεις:")
    stopsList = getStopsOfDept(
        stopsDict, JPSD, journeyPatterns, journeyPerDeparture, deptTime)
    print(stopsList)
```
Το πρόγραμμα τυπώνει στον χρήστη τα δρομολόγια `dep` για τη μέρα και τη γραμμή που αυτός έχει επιλέξει. Ακολούθως, αυτός καλείται να εισάγει μία από τις ώρες αναχώρησης αφίξεων που εμφανίζοναι μπροστά του, με το format με το οποίο αυτές τυπώνονται. Αν ο χρήστης δεν εισάγει έγκυρη ώρα άφιξης `deptTime`, τότε σε αυτόν εμφανίζονται οι στάσεις του πρώτου δρομολογίου της ημέρας. Εναλλακτικά, τυπώνονται οι στάσεις `stopsList` του δρομολογίου το οποίο αυτός επέλεξε.
```python
livedom = downloadLiveData(liveid,API_KEY)
[latList, lonList, addresses] = getLiveData(lineOperator, line_name, livedom)
if len(latList)>0:
    fig = plotLiveData(latList, lonList, addresses)

...

else:
    print('No Live Data!')
```
Με το `liveid` και το `API_KEY` από παραπάνω, κατεβάζουμε τα ζωντανά δεδομένα που θέλουμε μέσω της `downloadLiveData()` και τα αποθηκεύουμε στις λίστες `latList`,`lonList`,`addresses`, που εξηγούνται παραπάνω.
Αν οι λίστες δεν είναι κενές, σχεδιάζουμε τα δεδομένα σε έναν χάρτη `fig` με τη χρήση της `plotLiveData()`, και ακολουθεί ο Web Server. Εναλλακτικά, τυπώνεται στον χρήστη το μήνυμα _No Live Data!_ και το πρόγραμμα τερματίζει τη λειτουργία του.
## Web Server
```python
app = dash.Dash()
    app.layout = html.Div([
        dcc.Graph(figure=fig, id='live-update-graph'),
        dcc.Interval(
            id='interval-component',
            interval=10*1000,  # in milliseconds
            n_intervals=0)
    ])
```
Χρησιμοποιώντας το framework `Dash`, το οποίο βασίζεται στη React.js και στην Plotly.js, φτιάχνουμε μια εφαρμογή `app` η οποία περιλαμβάνει ένα διαδραστικό αντικείμενο `dcc.Graph`, που περιέχει τον χάρτη με τις θέσεις των λεωφορείων που θέλουμε να απεικονίσουμε, και ένα εργαλείο `dcc.Interval`, που καλεί περιοδικά ένα callback, με περίοδο `interval`=10s.
```python
    @app.callback(Output('live-update-graph', 'figure'),
                Input('interval-component', 'n_intervals'))
    def update_graph_live(interval):
        # latList[0] += 0.0002 #Fake motion if needed for showcase
        livedom = downloadLiveData(liveid,API_KEY)
        [latList, lonList, addresses] = getLiveData(lineOperator, line_name, livedom)
        if len(latList)>0:
            fig = plotLiveData(latList, lonList, addresses)
        return fig
```
Όταν συμβαίνει η κλήση του callback από το `Interval Component`, καλείται η συνάρτηση `update_graph_live(interval)`, η οποία χρησιμοποιεί συναρτήσεις που έχουν αναφερθεί προηγουμένως για τη λήψη και την αποτύπωση σε χάρτη των ζωντανών δεδομένων κίνησης μίας λεωφορειακής γραμμής, όταν φυσικά τα δεδομένα δεν είναι κενά. Η συνάρτηση αυτή επιστρέφει κάθε φορά τον ανανεωμένο (ή όχι) χάρτη.
```python
    app.run(
        host='0.0.0.0',
        port='8085')
```
Τρέχουμε την εφαρμογή `app`, επιλέγοντας ως `host` τη διεύθυνση `0.0.0.0`, για να διευκολύνει την υλοποίηση της εφαρμογής σε περιβάλλον docker container, και επιλέγοντας επίσης ως `port` τη θύρα `8085`.

## Testing
Για testing χρησιμοποιούμε το αρχείο `test_bus.py`. Για να μην τρέχει κάθε φορά ολόκληρο το πρόγραμμα `bus.py` με όλα τα inputs και τον web server, αποθηκεύουμε στο αρχείο `functionsToBeTested` τις συναρτήσεις των οποίων θέλουμε ενδεικτικά να ελέγξουμε την ορθότητα.
Στο πρώτο μέρος του κώδικα κατεβάζουμε και αποθηκεύουμε τα δεδομένα για τη γραμμή 5 του dataset 464, με τον ίδιο τρόπο που αυτό θα γινόταν στο κυρίως πρόγραμμα, χωρίς να βάζουμε χειροκίνητα εμείς εισόδους.
```python
expected_answer_1=[...]
expected_answer_2={...}
```
Στην λίστα `expected_answer_1` αποθηκεύουμε τα αποτελέσματα που περιμένουμε να πάρουμε αν τρέξουμε τη συνάρτηση `test_depTimes()` για τη γραμμή `5` τη μέρα `Monday`, από το dataset με `id=464`.
Στο λεξικό `expected_answer_2` αποθηκεύουμε τα αποτελέσματα που περιμένουμε από τη συνάρτηση `getStops()` για το dataset με `id=464`.
```python
def test_depTimes():
    output = functionsToBeTested.getDeps('Monday','5',dom)
    assert output==expected_answer_1

def test_stops():
    output = functionsToBeTested.getStops(dom)
    assert output==expected_answer_2
```
Τρέχουμε τις συναρτήσεις που θέλουμε να ελέγξουμε, και συγκρίνουμε τα αποτελέσματα τους με τα αναμενόμενα αποτελέσματα.