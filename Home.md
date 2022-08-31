
Wiki FRONTEND (En construccion)
Guia de creacion del portfolio
	EN ANGULAR, INDEX.HTML NO SE TOCA <- 

1) Crear repositorio en Github desktop
2) Instalar angular 
Npm install -g @angular/cli
3) dentro de la carpeta del proyecto, poner en el cmd :
Ng new ProyectoIntegrador_GuidoPilato
4) Crear npm (instalar node js desde la web si aun no esta)
  en angular – Generar componentes (Header, banner, etc)
 (ES IMPORTANTE haCERLO DESDE EL CMD PARA QUE SE IMPORTE TODO AUTOMATICO)
En cmd : 
Ng generate component components/header ó tambien
Ng g 	         c	 	 components/header

4) dentro de la carpeta del proyecto, poner en el cmd : 
Ng serve (para correr el servidor, y poder ir viendo la página a medida que la vamos modificando
5) correr “npm install bootstrap”, ni idea para que pero lo hacen.
En el archivo “angular.json”, Buscar “Styles”, y “script” y modificar éstas líneas
            "styles": [
              "src/styles.css",
              "node_modules/bootstrap/dist/css/bootstrap.css"
            ],
            "scripts": [
            "node_modules/bootstrap/js/bootstrap.bundle.js"
          ]},

Parar el servidor y volver a arrancarlo para ver que todo este bien. (ir a run – start debbuging, y luego hacer un “ng serve” por línea de comandos. 
6) en los css:
 /*media querys*/
/*Indica que "DE MINIMO 576PX", 
va a respoder de la siguiente manera*/
@media (min-width: 576px){
    #fotodeperfil{
        position: absolute;
        width: 15%;
        border-radius: 100%;
        box-shadow: 3px 3px 3px grey;
        left: 3%;
        top: 600px;
    }
    /*media querys*/
    /*Indica que "DE Máximo 576PX", 
va a respoder de la siguiente manera*/
    @media (max-width: 575px){
        #fotodeperfil{
            position: absolute;
            width: 30%;
            border-radius: 100%;
            box-shadow: 3px 3px 3px grey;
            left: 30%;
            top: 633px;
        }
}

    <div class="col-xs-12 col-sm-2 col-md-2 col-lg-2">
        <img src="../../../assets/fotoperfil.png" 
        class="img-fluid" id="fotodeperfil">
    </div>

*img-fluid hace que la imagen sea "responsive"
*col-xs-12 col-sm-2 col-md-2 col-lg-2"> -> Ésto indica lo que va a ocupar en cada rejilla (cuando esta dividida en 
col-xs-12 -> ocupa 12 columnas cuando esta “extra small”
 col-sm-2 -> ocupa 12 columnas cuando esta” small”
 col-md-2 -> ocupa 12 columnas cuando esta “médium”
col-lg-2-> ocupa 12 columnas cuando esta “large”
7) cada vez que se agregan componentes (Ng generate component components/experiencia), se agrega en app.Component.html  la línea
<app-experiencia></app-experiencia>

8) implementación de los círculos de skills
Npm i ng-circle-progress
*Sale de la página : https://www.npmjs.com/package/ng-circle-progress


Agregar las líneas en amarillo en app.module.ts:
import { ExperienciaComponent } from './components/experiencia/experiencia.component';
…..
import { NgCircleProgressModule } from 'ng-circle-progress';

@NgModule({
  declarations: [
    …….
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    NgCircleProgressModule.forRoot({})
  ],
  providers: [],

La estructura queda armada de la siguiente manera :
en el app-header :
		    <app-logo-ap></app-logo-ap>
		    <app-social></app-social>
		    <app-banner></app-banner>
		
		En el app-component:
		<app-header></app-header>
		<app-acercade></app-acercade>
		<app-experiencia></app-experiencia>
		<app-educacion></app-educacion>
		<app-hys></app-hys>
		<app-proyecto></app-proyecto>
		<app-footer></app-footer>



