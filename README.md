#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define NUM_AREAS 8
#define NUM_PREGUNTAS 32

typedef struct {
	char nombre[60];
	char descripcion[200];
	char carreras[250];
	int puntaje;
	float porcentaje;
} Area;

typedef struct {
	char texto[200];
	int area;
} Pregunta;

Area areas[NUM_AREAS];

Pregunta preguntas[NUM_PREGUNTAS] = {
	{"Me gusta investigar y descubrir cosas nuevas.", 0},
{"Me interesa realizar experimentos cientificos.", 0},
	{"Disfruto analizar datos y resolver problemas.", 0},
{"Me interesa conocer como funciona la naturaleza.", 0},
		
	{"Me gusta utilizar computadores y tecnologia.", 1},
{"Me interesa aprender programacion.", 1},
	{"Disfruto resolver problemas tecnologicos.", 1},
{"Me interesa crear aplicaciones digitales.", 1},
		
	{"Me gusta ayudar a las personas a cuidar su salud.", 2},
{"Me interesa conocer el funcionamiento del cuerpo.", 2},
	{"Me gustaria trabajar en el area de la salud.", 2},
{"Me interesa el bienestar fisico y mental.", 2},
		
	{"Me gusta ensenar y compartir conocimientos.", 3},
{"Disfruto trabajar en equipo.", 3},
	{"Me interesa ayudar a resolver problemas sociales.", 3},
{"Me gusta escuchar y orientar a otras personas.", 3},
		
	{"Me gusta dibujar y crear diseños.", 4},
{"Me interesa la fotografia y la comunicacion.", 4},
	{"Disfruto expresar mis ideas artisticamente.", 4},
{"Me gusta crear contenido audiovisual.", 4},
		
	{"Me interesa administrar negocios.", 5},
{"Me gusta organizar proyectos y actividades.", 5},
	{"Me interesa aprender sobre economia.", 5},
{"Me gustaria dirigir una empresa.", 5},
		
	{"Me preocupa el cuidado del medio ambiente.", 6},
{"Me interesa proteger los recursos naturales.", 6},
	{"Me gusta conocer los ecosistemas.", 6},
{"Me interesa trabajar en proyectos ambientales.", 6},
		
	{"Me interesa conocer las leyes y los derechos.", 7},
{"Me gusta defender las ideas y opiniones.", 7},
	{"Me interesa participar en decisiones sociales.", 7},
{"Me gustaria liderar proyectos comunitarios.", 7}
};

void inicializarAreas() {
	char *nombres[NUM_AREAS] = {
		"Cientifica e investigacion",
			"Tecnologia e informatica",
			"Salud y bienestar",
			"Social y educacion",
			"Arte y comunicacion",
			"Administracion y negocios",
			"Ambiente y territorio",
			"Derecho y liderazgo"
	};
	
	char *descripciones[NUM_AREAS] = {
		"Interes por investigar, experimentar y descubrir nuevos conocimientos.",
			"Interes por la tecnologia, programacion y herramientas digitales.",
			"Interes por la salud, el cuidado y bienestar de las personas.",
			"Interes por la educacion, sociedad y relaciones humanas.",
			"Interes por la creatividad, expresion y comunicacion.",
			"Interes por los negocios, economia y administracion.",
			"Interes por la naturaleza y proteccion ambiental.",
			"Interes por las leyes, justicia y liderazgo."
	};
	
	char *carreras[NUM_AREAS] = {
		"Biologia, Quimica, Fisica y Matematicas",
			"Ingenieria de Sistemas, Informatica y Software",
			"Medicina, Enfermeria y Psicologia",
			"Licenciaturas, Trabajo Social y Sociologia",
			"Diseno, Comunicacion Social y Artes",
			"Administracion, Contaduria y Economia",
			"Ingenieria Ambiental, Ecologia y Agronomia",
			"Derecho, Ciencia Politica y Gobierno"
	};
	
	for (int i = 0; i < NUM_AREAS; i++) {
		strcpy(areas[i].nombre, nombres[i]);
		strcpy(areas[i].descripcion, descripciones[i]);
		strcpy(areas[i].carreras, carreras[i]);
		areas[i].puntaje = 0;
		areas[i].porcentaje = 0;
	}
}

void registrarEstudiante(char nombre[], int *edad) {
	printf("\n========== REGISTRO ==========\n");
	
	printf("Ingrese su nombre completo: ");
	fgets(nombre, 100, stdin);
	nombre[strcspn(nombre, "\n")] = '\0';
	
	do {
		printf("Ingrese su edad: ");
		
		if (scanf("%d", edad) != 1) {
			printf("Ingrese una edad valida.\n");
			while (getchar() != '\n');
			*edad = 0;
		}
		
	} while (*edad < 14 || *edad > 99);
	
	while (getchar() != '\n');
	
	printf("\nRegistro completado correctamente.\n");
}

void realizarCuestionario() {
	int respuesta;
	
	printf("\n========== CUESTIONARIO ==========\n");
	printf("Responda cada pregunta del 1 al 5.\n");
	printf("1 = Muy poco\n");
	printf("2 = Poco\n");
	printf("3 = Normal\n");
	printf("4 = Mucho\n");
	printf("5 = Muchisimo\n");
	
	for (int i = 0; i < NUM_PREGUNTAS; i++) {
		do {
			printf("\nPregunta %d: %s\n",
				   i + 1, preguntas[i].texto);
			
			printf("Su respuesta: ");
			
			if (scanf("%d", &respuesta) != 1) {
				printf("Debe ingresar un numero.\n");
				while (getchar() != '\n');
				respuesta = 0;
			}
			
		} while (respuesta < 1 || respuesta > 5);
		
		areas[preguntas[i].area].puntaje += respuesta;
	}
	
	while (getchar() != '\n');
	
	printf("\nCuestionario finalizado.\n");
}

void calcularResultados() {
	for (int i = 0; i < NUM_AREAS; i++) {
		areas[i].porcentaje =
			(areas[i].puntaje / 20.0f) * 100.0f;
	}
}

void ordenarAreas() {
	Area temporal;
	
	for (int i = 0; i < NUM_AREAS - 1; i++) {
		for (int j = i + 1; j < NUM_AREAS; j++) {
			
			if (areas[j].puntaje > areas[i].puntaje) {
				temporal = areas[i];
				areas[i] = areas[j];
				areas[j] = temporal;
			}
		}
	}
}

void mostrarResultados(char nombre[], int edad) {
	printf("\n====================================\n");
	printf("       RESULTADOS ORIENTA-T\n");
	printf("====================================\n");
	
	printf("Estudiante: %s\n", nombre);
	printf("Edad: %d\n", edad);
	
	printf("\nRESULTADOS POR AREA:\n");
	
	for (int i = 0; i < NUM_AREAS; i++) {
		printf("\n%d. %s\n", i + 1, areas[i].nombre);
		printf("Puntaje: %d / 20\n", areas[i].puntaje);
		printf("Porcentaje: %.2f%%\n", areas[i].porcentaje);
	}
	
	printf("\n====================================\n");
	printf("     TUS TRES AREAS DESTACADAS\n");
	printf("====================================\n");
	
	for (int i = 0; i < 3; i++) {
		printf("\n%d. %s\n", i + 1, areas[i].nombre);
		
		printf("Descripcion: %s\n",
			   areas[i].descripcion);
		
		printf("Carreras recomendadas: %s\n",
			   areas[i].carreras);
		
		printf("Afinidad: %.2f%%\n",
			   areas[i].porcentaje);
	}
	
	printf("\n====================================\n");
}

void guardarResultados(char nombre[], int edad) {
	FILE *archivo;
	
	archivo = fopen("resultados_orienta_t.csv", "a");
	
	if (archivo == NULL) {
		printf("\nNo se pudo guardar el archivo.\n");
		return;
	}
	
	fprintf(archivo, "Estudiante,Edad,Area,Puntaje,Porcentaje\n");
	
	for (int i = 0; i < NUM_AREAS; i++) {
		fprintf(archivo, "\"%s\",%d,\"%s\",%d,%.2f\n",
				nombre,
				edad,
				areas[i].nombre,
				areas[i].puntaje,
				areas[i].porcentaje);
	}
	
	fclose(archivo);
	
	printf("\nResultados guardados correctamente.\n");
	printf("Archivo: resultados_orienta_t.csv\n");
}

int main() {
	char nombre[100];
	int edad;
	
	printf("\n");
	printf("====================================\n");
	printf("             ORIENTA-T\n");
	printf("     Aplicacion de Orientacion\n");
	printf("             Vocacional\n");
	
	printf("====================================\n");
	
	printf("\nBienvenido a ORIENTA-T.\n");
	printf("Descubre tus intereses vocacionales.\n");
	
	inicializarAreas();
	
	registrarEstudiante(nombre, &edad);
	
	realizarCuestionario();
	
	calcularResultados();
	
	ordenarAreas();
	
	mostrarResultados(nombre, edad);
	
	guardarResultados(nombre, edad);
	
	printf("\nGracias por utilizar ORIENTA-T.\n");
	
	return 0;
}
