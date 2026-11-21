downtime.

The only reliable way to develop this application is to use an appropriate architecture from the start.

![](bbox=[0.303, 0.192, 0.759, 0.57])

The video for this chapter and the following sections describe the setup.

# 1. One PostgreSQL Database Server

A single PostgreSQL database server implements a quiz database with the following data tables:

+   * question: question text
+   * answer: answer text with correct/incorrect flags
+   * game: individual game instances and configurations
+   * player: players connected to each game
+   * pubsub: data shared to all WebSocket servers when specific events occur