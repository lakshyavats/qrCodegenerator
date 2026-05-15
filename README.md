<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Item Details</title>

  <style>
    body{
      font-family: Arial, sans-serif;
      background:#f4f4f4;
      display:flex;
      justify-content:center;
      align-items:center;
      height:100vh;
      margin:0;
    }

    .card{
      background:white;
      width:400px;
      padding:30px;
      border-radius:15px;
      box-shadow:0 5px 20px rgba(0,0,0,0.1);
      text-align:center;
    }

    h1{
      color:#222;
      margin-bottom:20px;
    }

    .label{
      font-size:14px;
      color:#777;
      margin-top:15px;
    }

    .value{
      font-size:22px;
      font-weight:bold;
      color:#000;
      margin-top:5px;
      word-wrap:break-word;
    }
  </style>
</head>

<body>

  <div class="card">
    <h1>Item Details</h1>

    <div class="label">Item Code</div>
    <div class="value" id="code">Loading...</div>

    <div class="label">Description</div>
    <div class="value" id="desc">Loading...</div>

    <div class="label">Category</div>
    <div class="value" id="cat">Loading...</div>
  </div>

  <script>
    const params = new URLSearchParams(window.location.search);

    const code = params.get("code");
    const desc = params.get("desc");
    const cat = params.get("cat");

    document.getElementById("code").innerText = code || "N/A";
    document.getElementById("desc").innerText = desc || "N/A";
    document.getElementById("cat").innerText = cat || "N/A";
  </script>

</body>
</html>
