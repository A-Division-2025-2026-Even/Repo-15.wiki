<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Coin Sorting & Counting Machine Diagram</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f9f9f9;
      margin: 20px;
    }
    h1 {
      text-align: center;
      color: #333;
    }
    p {
      text-align: center;
      font-style: italic;
    }
    .diagram {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin-top: 40px;
      position: relative;
    }
    .unit {
      background: #fff;
      border: 2px solid #005a9c;
      border-radius: 8px;
      padding: 15px;
      width: 280px;
      margin: 40px 0;
      text-align: left;
      position: relative;
    }
    .unit h2 {
      color: #005a9c;
      font-size: 18px;
      margin-bottom: 10px;
    }
    .unit ul {
      list-style-type: disc;
      padding-left: 20px;
      font-size: 14px;
    }
    /* Connector line */
    .unit::after {
      content: "";
      position: absolute;
      bottom: -40px;
      left: 50%;
      transform: translateX(-50%);
      width: 2px;
      height: 40px;
      background: #005a9c;
    }
    /* Arrow head */
    .unit::before {
      content: "▼";
      font-size: 20px;
      color: #005a9c;
      position: absolute;
      bottom: -25px;
      left: 50%;
      transform: translateX(-50%);
    }
    /* Remove connector from last box */
    .unit:last-child::after,
    .unit:last-child::before {
      content: none;
    }
  </style>
</head>
<body>

  <h1>Functional Clustering: Coin Sorting & Counting Machine</h1>
  <p>KLE Technological University</p>

  <div class="diagram">
    <div class="unit">
      <h2>1. Coin Handling Unit</h2>
      <ul>
        <li>Accept coins</li>
        <li>Sense coin entry</li>
        <li>Guide coins</li>
        <li>Control coin flow</li>
        <li>Prevent jams</li>
      </ul>
    </div>

    <div class="unit">
      <h2>2. Coin Sorting Unit</h2>
      <ul>
        <li>Detect coin diameter</li>
        <li>Compare sizes</li>
        <li>Direct coins to slots</li>
        <li>Separate coin types</li>
        <li>Ensure accurate sorting</li>
        <li>Prevent wrong sorting</li>
      </ul>
    </div>

    <div class="unit">
      <h2>3. Counting & Interface Unit</h2>
      <ul>
        <li>Detect passing coins</li>
        <li>Count coins</li>
        <li>Display count</li>
        <li>Start / Stop machine</li>
        <li>Process completion indication</li>
        <li>Show errors</li>
      </ul>
    </div>
  </div>

</body>
</html>
