# Puzzle-fish
/* General styling */
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f4f6f8;
}

/* CSS GRID LAYOUT */
.grid-container {
  display: grid;
  grid-template-rows: auto 1fr auto;
  gap: 20px;
  padding: 20px;
}

/* Header */
.header {
  background-color: #1e88e5;
  color: white;
  padding: 20px;
  text-align: center;
}

/* Puzzle Section */
.puzzle-section {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
}

/* FLEXBOX PUZZLE */
.puzzle-container {
  display: flex;
  flex-wrap: wrap;
  width: 600px;
  margin: 0 auto;
  border: 3px solid #333;
}

.puzzle-container img {
  width: 200px;
  height: 150px;
}

/* Hidden faulty piece */
.hidden {
  display: none;
}

/* Info Section */
.info-section {
  background-color: #e3f2fd;
  padding: 20px;
  border-radius: 8px;
}