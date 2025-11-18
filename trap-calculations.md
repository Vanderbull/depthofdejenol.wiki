#include "traps_calculations.h"

// Example: Calculate trap disarm chance
double disarm = disarmTrapChance(20, 18, 6, 7.5, 5, 4);
// Example: Calculate trap identify chance (use uncapped disarm for identify)
double uncappedDisarm = /* calculate with raw formula, don't clamp */;
double identify = identifyTrapChance(18, 5, 12, 6, uncappedDisarm);

// Example: thieving ability params
double X = thievingParam(20, 18, 6, 7.5);
double Y = thievingParam(2, 2, 1, 5);
double Z = thievingParam(30, 40, 999, 9);
double ability = thievingAbility(X, Y, Z);