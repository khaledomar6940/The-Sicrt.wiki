<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>لعبة السر</title>
  <link href="https://fonts.googleapis.com/css2?family=San+Francisco&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <div id="players-list">
      <h2>أضف اللاعبين</h2>
      <label for="player-name">إسم اللاعب:</label>
      <input type="text" id="player-name" placeholder="أدخل إسم اللاعب" />
      <button id="add-player-btn">إضافة لاعب</button>
      <ul id="players"></ul>
      <button id="start-game-btn">موافق</button>
    </div>
    <div id="game" style="display: none;">
      <h2>السر:</h2>
      <div class="secret-card">
        <p id="secret-text">اضغط لعرض السر</p>
      </div>
      <button id="next-secret-btn">السر التالي</button>
      <button id="new-round-btn">لعب جولة جديدة</button>
      <button id="end-game-btn">نهاية اللعبة</button>
    </div>
  </div>
  <script src="script.js"></script>
</body>
</html>