<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Coin Sorting & Counting Machine</title>
  <style>
    ul {
      list-style-type: none;
      margin: 0;
      padding: 0;
    }
    li {
      margin: 6px 0;
      padding-left: 20px;
      position: relative;
    }
    li::before {
      content: "";
      position: absolute;
      left: 0;
      top: 10px;
      width: 12px;
      height: 1px;
      background: #000;
    }
    li::after {
      content: "";
      position: absolute;
      left: 0;
      top: 0;
      width: 1px;
      height: 100%;
      background: #000;
    }
    li:last-child::after {
      height: 10px;
    }
    .root {
      font-weight: bold;
      font-size: 18px;
      margin-bottom: 10px;
    }
    .unit {
      font-weight: bold;
      color: #2a4d8f;
    }
  </style>
</head>
<body>
  <div class="root">Coin Sorting & Counting Machine</div>
  <ul>
    <li>
      <span class="unit">1. Coin Handling Unit</span>
      <ul>
        <li>Accept coins</li>
        <li>Sense coin entry</li>
        <li>Guide coins</li>
        <li>Control coin flow</li>
        <li>Prevent jams</li>
      </ul>
    </li>
    <li>
      <span class="unit">2. Coin Sorting Unit</span>
      <ul>
        <li>Detect coin diameter</li>
        <li>Compare sizes</li>
        <li>Direct coins to slots</li>
        <li>Separate coin types</li>
        <li>Ensure accurate sorting</li>
        <li>Prevent wrong sorting</li>
      </ul>
    </li>
    <li>
      <span class="unit">3. Counting & Interface Unit</span>
      <ul>
        <li>Detect passing coins</li>
        <li>Count coins</li>
        <li>Display count</li>
        <li>Start / Stop machine</li>
        <li>Process completion indication</li>
        <li>Show errors</li>
      </ul>
    </li>
    <li>
      <span class="unit">4. Storage / Casing Unit</span>
      <ul>
        <li>Store coins in bins</li>
        <li>Provide structural support</li>
        <li>Protect components</li>
        <li>Allow easy collection</li>
      </ul>
    </li>
  </ul>
</body>
</html>
