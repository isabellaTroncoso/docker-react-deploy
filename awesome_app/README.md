Dockerize React-app

Först dockeriserade jag min React-applikation. Jag började med att köra npm run build som skapar en dist-mapp. Sedan skrev jag en nginx.conf för att serva en single-page app. I Dockerfile använder jag nginx:alpine, kopierar in konfigurationen och mina byggda filer. Jag byggde containern lokalt med docker build -t awesome_app . och testade med docker run -p 8080:80 awesome_app. På det sättet visste jag att applikationen fungerade i containern innan jag pushade till Azure.

Nästa steg var att pusha containern till Azure Container Registry. Jag loggade in med docker login <acr-name>.azurecr.io. Sen taggade jag min image:
docker tag awesome_app <acr-name>.azurecr.io/awesome_app:latest
Och pushade den med docker push <acr-name>.azurecr.io/awesome_app:latest.
Nu finns min container tillgänglig i molnet via ACR.

Sista steget var att dra containern från ACR till Azure App Service. När jag skapade min App Service valde jag "Docker container" som deployment-metod och angav min image från ACR. Azure drog då ner bilden och startade upp containern. När den var igång kunde jag gå in på URL:en https://<appname>.azurewebsites.net och se min React-app köras från containern.

Sammanfattningsvis gick flödet från att bygga och dockerisera min React-app, till att pusha imagen till Azure Container Registry, och sedan använda Azure App Service för att dra ner och köra containern. På det sättet har jag visat att jag kan gå hela vägen från kod → container → molndeployment.