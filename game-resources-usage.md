// In any other part of your game code (.cpp file)

#include "game_resources.h"
// ... other includes

void GameWidget::paintEvent(QPaintEvent* event) {
    QPainter painter(this);

    // Get the player image using its key
    QPixmap playerImage = GameResources::getPixmap("player_sprite");

    // Get the background image
    QPixmap background = GameResources::getPixmap("background_1");

    // Draw the background
    painter.drawPixmap(0, 0, background);

    // Draw the player at a specific location
    painter.drawPixmap(100, 200, playerImage);

    // Draw an enemy
    painter.drawPixmap(500, 300, GameResources::getPixmap("enemy_basic"));
}