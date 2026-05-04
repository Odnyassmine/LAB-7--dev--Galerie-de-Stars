# StarsGallery

Application Android développée en Java permettant d’afficher une liste de stars avec leurs images et leurs notes.

##Fonctionnalités

- Splash Screen animé
- Liste des stars avec image et rating
- Recherche dynamique (SearchView)
- Partage de l’application
- Modification de la note via popup

##Structure du projet

com.example.starsgallery

- beans → classe Star  
- dao → interface IDao  
- service → StarService (Singleton + CRUD)  
- adapter → StarAdapter (RecyclerView + Filter)  
- ui → SplashActivity, ListActivity  

##Technologies

- Java
- Android SDK
- RecyclerView
- Glide
- CircleImageView






