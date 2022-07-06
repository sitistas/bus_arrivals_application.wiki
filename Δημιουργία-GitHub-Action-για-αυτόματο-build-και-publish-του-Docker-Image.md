Κάθε φορά που γίνεται push στο main branch, ή κάθε φορά που εμείς το κάνουμε χειροκίνητα, εκτελείται ένα GitHub Action που κάνει build το Docker Image & μετά αυτόματα γίνεται publish στο Docker Hub. Ας δούμε λίγο την δομή του αρχείου [docker-image.yml](https://github.com/sitistas/bus_arrivals_application/blob/main/.github/workflows/docker-image.yml) που επιτρέπει την δημιουργία αυτού του workflow:

```yml
name: bus_arrivals_application_image

on:
  push:
    branches: [main]
  pull_request:
    branches: none

  # Allow running the workflow from the Actions Tab
  workflow_dispatch:
```

| Εντολή | Περιγραφή |
| --- | --- |
| on: | Πότε θα γίνεται trigger του workflow |
| push: branches: main | Trigger όταν γίνεται push στο main branch |
| workflow_dispatch: | Προσθήκη επιλογής για χειροκίνητη εκτέλεση του Action μέσω του Actions Tab στο GitHub |


```yml
jobs:

  build:

    runs-on: ubuntu-latest

    steps:
    -
      name: Checkout # Give access to the workflow
      uses: actions/checkout@v2
    -
      name: Create .env file
      run: echo ${{secrets.API_KEY}} > .env
    -
      name: Login to Docker Hub
      uses: docker/login-action@v1
      with:
        username: ${{ secrets.DOCKER_HUB_USERNAME }}
        password: ${{ secrets.DOCKER_HUB_ACCESS_TOKEN }}
    -
      name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
    -
      name: Build and push
      uses: docker/build-push-action@v2
      with:
        context: .
        file: ./Dockerfile
        push: true
        tags: ${{ secrets.DOCKER_HUB_USERNAME }}/bus_arrivals_application:latest
        # Using build cache to reduce build time and reduce number of pulls in Docker Hub
        cache-from: type=registry,ref=${{ secrets.DOCKER_HUB_USERNAME }}/bus_arrivals_application:buildcache
        cache-to: type=registry,ref=${{ secrets.DOCKER_HUB_USERNAME }}/bus_arrivals_application:buildcache,mode=max
```

Όλα τα παραπάνω steps αφορούν το Build & Push του Docker Image 
Συνοπτικά:
* Γίνεται δημιουργία του `.env` αρχείου που περιλαμβάνει το API_KEY
* Γίνεται login στο Docker Hub
* Γίνεται build του Image με όνομα konsitistas/bus_arrivals_application:latest με χρήση του Dockerfile που βρίσκεται στον root φάκελο
* Χρησιμοποιείται cache για μείωση του χρόνου δημιουργίας του Docker Image, καθώς δεν χρειάζεται το κατέβασμα όλων των απαιτούμενων images