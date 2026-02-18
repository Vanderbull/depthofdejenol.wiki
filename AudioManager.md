#include "AudioManager.h"  
// To play music  
AudioManager::instance()->playMusic("qrc:/assets/music/main_theme.mp3");  

// To play a sound effect  
AudioManager::instance()->playSound("qrc:/assets/sfx/sword_clink.wav");   

// To change volume  
AudioManager::instance()->setMusicVolume(0.5f);  