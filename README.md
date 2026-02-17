<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>火影8强淘汰赛</title>
<style>
  body{
    background:#111;
    color:#fff;
    font-family:Arial,sans-serif;
    padding:20px;
  }
  .title{
    text-align:center;
    color:#ff4444;
    font-size:26px;
  }
  .bracket{
    display:flex;
    justify-content:center;
    align-items:center;
    gap:20px;
    margin-top:30px;
  }
  .round{
    display:flex;
    flex-direction:column;
    gap:45px;
    width:140px;
  }
  .item{
    background:#222;
    border:2px solid #777;
    border-radius:8px;
    height:55px;
    display:flex;
    align-items:center;
    justify-content:center;
    font-weight:bold;
    text-align:center;
    padding:5px;
  }
  .win{
    background:#ff4444;
    color:#000;
    border-color:#ffaa00;
  }
  .champion{
    background:#ffaa00 !important;
    color:#000 !important;
    font-size:16px;
    height:70px;
  }
</style>
</head>
<body>

<h1 class="title">🏆 火影8强单挑擂台赛</h1>

<div class="bracket">
  <!-- 8强 -->
  <div class="round">
    <div class="item">1. </div>
    <div class="item">2. </div>
    <div class="item">3. </div>
    <div class="item">4. </div>
    <div class="item">5. </div>
    <div class="item">6. </div>
    <div class="item">7. </div>
    <div class="item">8. </div>
  </div>

  <!-- 4强 -->
  <div class="round">
    <div class="item">胜者1-2</div>
    <div class="item">胜者3-4</div>
    <div class="item">胜者5-6</div>
    <div class="item">胜者7-8</div>
  </div>

  <!-- 决赛 -->
  <div class="round">
    <div class="item">半决赛胜者A</div>
    <div class="item">半决赛胜者B</div>
  </div>

  <!-- 冠军 -->
  <div class="round">
    <div class="item champion">👑 冠军</div>
  </div>
</div>

</body>
</html>
