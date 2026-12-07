
#include <Adafruit_CircuitPlayground.h>
 
// =====================================================
// COULEURS :))
// =====================================================
 
#define VERT   1
#define BLEU   2
#define VIOLET 3
 
 
// =====================================================
// VARIABLES
// =====================================================
 
// Couleur choisie
int choix = VERT;
 
// Positions des trois coureurs
int positionVert = 0;
int positionBleu = 0;
int positionViolet = 0;
 
// Vitesses des coureurs
// + le nombre est petit + la coureur est fast af BOYYYYY
int vitesseVert;
int vitesseBleu;
int vitesseViolet;
 
// Temps accumulé par chaque coureur
int tempsVert = 0;
int tempsBleu = 0;
int tempsViolet = 0;
 
// Temps de la dernière mise à jour
int dernierTemps = 0;
 
// La course est elle en cours?
bool course = false;
 
 
// =====================================================
// SETUP
// =====================================================
 
void setup() {
 
  CircuitPlayground.begin();
 
  CircuitPlayground.setBrightness(40);
 
  CircuitPlayground.clearPixels();
 
   // Permet d'obtenir un random différent. random dude sur reddit:"
  //If there isn't a random seed, then the random numbers that are generated will seem like the same repeatable pattern.
  //For example, it is easier perceived graphically in random terrain map generation."
  randomSeed(analogRead(A0));
 
  // Afficher le choix initial
  afficherChoix();
}
 
 
// =====================================================
// LOOP
// =====================================================
 
void loop() {
 
  // ---------------------------------------------------
  // BOUTON A
  // Changer couleur
  // ---------------------------------------------------
 
  if (CircuitPlayground.leftButton() && !course) {
 
    choix++;
 
    if (choix > VIOLET) {
      choix = VERT;
    }
 
    afficherChoix();
 
    attendreBouton();
  }
 
 
  // ---------------------------------------------------
  // BOUTON B
  // Lancer course
  // ---------------------------------------------------
 
  if (CircuitPlayground.rightButton() && !course) {
 
    lancerCourse();
 
    attendreBouton();
  }
}
 
 
// =====================================================
// AFFICHER LE CHOIX DE PLAYER (COULEUR)
// =====================================================
 
void afficherChoix() {
 
  CircuitPlayground.clearPixels();
 
  if (choix == VERT) {
 
    // Vert
    allumerToutesLesLEDs(0, 255, 0);
 
  }
 
  else if (choix == BLEU) {
 
    // Bleu
    allumerToutesLesLEDs(0, 0, 255);
 
  }
 
  else if (choix == VIOLET) {
 
    // Violet
    allumerToutesLesLEDs(255, 0, 255);
  }
 
 
  delay(300);
 
  CircuitPlayground.clearPixels();
}
 
 
// =====================================================
// LANCER COURSE
// =====================================================
 
void lancerCourse() {
 
  course = true;
 
 
  // ---------------------------------------------------
  // REMISE À 0
  // ---------------------------------------------------
 
  positionVert = 0;
  positionBleu = 0;
  positionViolet = 0;
 
  tempsVert = 0;
  tempsBleu = 0;
  tempsViolet = 0;
 
 
  // ---------------------------------------------------
  // VITESSES RANDOM
  // ---------------------------------------------------
 
  // Chaque couleur reçoit une vitesse UNE SEULE FOIS.
 
  vitesseVert = random(150, 401);
  vitesseBleu = random(150, 401);
  vitesseViolet = random(150, 401);
 
 
  // ---------------------------------------------------
  // COMPTE À REBOURS
  // ---------------------------------------------------
 
  compteARebours();
 
 
  // ---------------------------------------------------
  // DÉBUT CHRONO
  // ---------------------------------------------------
 
  dernierTemps = millis();
 
 
  // ---------------------------------------------------
  // COURSE
  // ---------------------------------------------------
 
  while (course) {
 
    unsigned long maintenant = millis();
 
    unsigned long deltaTime =
      maintenant - dernierTemps;
 
    dernierTemps = maintenant;
 
 
    // Ajouter le temps écoulé
    tempsVert += deltaTime;
    tempsBleu += deltaTime;
    tempsViolet += deltaTime;
 
 
    // -------------------------------------------------
    // VERT
    // -------------------------------------------------
 
    if (tempsVert >= vitesseVert) {
 
      positionVert++;
 
      tempsVert = 0;
    }
 
 
    // -------------------------------------------------
    // BLEU
    // -------------------------------------------------
 
    if (tempsBleu >= vitesseBleu) {
 
      positionBleu++;
 
      tempsBleu = 0;
    }
 
 
    // -------------------------------------------------
    // VIOLET
    // -------------------------------------------------
 
    if (tempsViolet >= vitesseViolet) {
 
      positionViolet++;
 
      tempsViolet = 0;
    }
 
 
    // -------------------------------------------------
    // AFFICHER LA COURSE
    // -------------------------------------------------
 
    afficherCourse();
 
 
    // -------------------------------------------------
    // VÉRIFIER LE WINNER
    // -------------------------------------------------
 
    if (positionVert >= 9) {
 
      terminerCourse(VERT);
 
    }
 
    else if (positionBleu >= 9) {
 
      terminerCourse(BLEU);
 
    }
 
    else if (positionViolet >= 9) {
 
      terminerCourse(VIOLET);
 
    }
 
 
    delay(10);
  }
}
 
 
// =====================================================
// AFFICHER COURSE
// =====================================================
 
void afficherCourse() {
 
  CircuitPlayground.clearPixels();
 
 
  // ---------------------------------------------------
  // VERT
  // ---------------------------------------------------
 
  CircuitPlayground.setPixelColor(
    positionVert,
    0,
    255,
    0
  );
 
 
  // ---------------------------------------------------
  // BLEU
  // ---------------------------------------------------
 
  CircuitPlayground.setPixelColor(
    positionBleu,
    0,
    0,
    255
  );
 
 
  // ---------------------------------------------------
  // VIOLET
  // ---------------------------------------------------
 
  CircuitPlayground.setPixelColor(
    positionViolet,
    255,
    0,
    255
  );
}
 
 
// =====================================================
// COMPTE À REBOURS
// =====================================================
 
void compteARebours() {
 
  // 3
  CircuitPlayground.clearPixels();
 
  CircuitPlayground.setPixelColor(
    0,
    255,
    0,
    0
  );
 
  CircuitPlayground.playTone(400, 250);
 
  delay(500);
 
 
  // 2
  CircuitPlayground.clearPixels();
 
  CircuitPlayground.setPixelColor(
    0,
    255,
    150,
    0
  );
 
  CircuitPlayground.playTone(500, 250);
 
  delay(500);
 
 
  // 1
  CircuitPlayground.clearPixels();
 
  CircuitPlayground.setPixelColor(
    0,
    255,
    255,
    0
  );
 
  CircuitPlayground.playTone(600, 250);
 
  delay(500);
 
 
  // GO !
  allumerToutesLesLEDs(
    255,
    255,
    255
  );
 
  CircuitPlayground.playTone(900, 300);
 
  delay(300);
 
  CircuitPlayground.clearPixels();
}
 
 
// =====================================================
// TERMINERCOURSE
// =====================================================
 
void terminerCourse(int gagnant) {
 
  course = false;
 
 
  // ---------------------------------------------------
  // LE JOUEUR IS A WINNER
  // ---------------------------------------------------
 
  if (gagnant == choix) {
 
    animationVictoire(gagnant);
 
  }
 
 
  // ---------------------------------------------------
  // LE JOUEUR A PERDU BOUHOU
  // ---------------------------------------------------
 
  else {
 
    animationDefaite();
  }
 
 
  delay(1500);
 
  CircuitPlayground.clearPixels();
}
 
 
// =====================================================
// ANIMATION DE VICTOIRE
// =====================================================
 
void animationVictoire(int couleur) {
 
  int rouge = 0;
  int vert = 0;
  int bleu = 0;
 
 
  // Déterminer la couleur
  if (couleur == VERT) {
    rouge = 0;
    vert = 255;
    bleu = 0;
 
  }
 
  else if (couleur == BLEU) {
 
    rouge = 0;
    vert = 0;
    bleu = 255;
 
  }
 
  else if (couleur == VIOLET) {
 
    rouge = 255;
    vert = 0;
    bleu = 255;
  }
 
 
  // ---------------------------------------------------
  // Animation
  // ---------------------------------------------------
 
  for (int i = 0; i < 5; i++) {
 
    allumerToutesLesLEDs(
      rouge,
      vert,
      bleu
    );
 
    CircuitPlayground.playTone(
      500 + i * 100,
      100
    );
 
    delay(150);
 
 
    CircuitPlayground.clearPixels();
 
    delay(100);
  }
 
 
  // ---------------------------------------------------
  // Mélodie finale
  // ---------------------------------------------------
 
  CircuitPlayground.playTone(523, 150);
  delay(50);
 
  CircuitPlayground.playTone(659, 150);
  delay(50);
 
  CircuitPlayground.playTone(784, 250);
 
 
  // Garder la couleur gagnante
  allumerToutesLesLEDs(
    rouge,
    vert,
    bleu
  );
}
 
 
// =====================================================
// ANIMATION DE DÉFAITE
// =====================================================
 
void animationDefaite() {
 
  // Tout devient rouge
  allumerToutesLesLEDs(
    255,
    0,
    0
  );
 
 
  // Son de défaite
  CircuitPlayground.playTone(
    180,
    350
  );
 
  delay(100);
 
  CircuitPlayground.playTone(
    100,
    500
  );
 
 
  // Faire clignoter le rouge
  for (int i = 0; i < 3; i++) {
 
    allumerToutesLesLEDs(
      255,
      0,
      0
    );
 
    delay(200);
 
    CircuitPlayground.clearPixels();
 
    delay(150);
  }
 
 
  allumerToutesLesLEDs(
    255,
    0,
    0
  );
}
 
 
// =====================================================
// ALLUMER TOUTES LES LEDS
// =====================================================
 
void allumerToutesLesLEDs(
  int rouge,
  int vert,
  int bleu
) {
 
  for (int i = 0; i < 10; i++) {
 
    CircuitPlayground.setPixelColor(
      i,
      rouge,
      vert,
      bleu
    );
  }
}
 
 
// =====================================================
// ATTENDRE QUE LE BOUTON SOIT RELÂCHÉ
// =====================================================
 
void attendreBouton() {
 
  delay(200);
 
 
  while (
    CircuitPlayground.leftButton() ||
    CircuitPlayground.rightButton()
  ) {
 
    delay(10);
  }
}
 
