<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Coin Sorting & Counting Machine</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      background-color: #f9f9f9;
    }
    h1 {
      text-align: center;
      color: #333;
    }
    .unit {
      background: #fff;
      border: 2px solid #ccc;
      border-radius: 8px;
      padding: 15px;
      margin: 20px 0;
    }
    .unit h2 {
      color: #005a9c;
      margin-bottom: 10px;
    }
    ul {
      list-style-type: disc;
      padding-left: 20px;
    }
  </style>
</head>
<body>

  <h1>Functional Clustering: Coin Sorting & Counting Machine</h1>
  <p style="text-align:center;"><em>KLE Technological University</em></p>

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

</body>
</html>
<table border="1" cellspacing="0" cellpadding="8">
  <caption><strong>Activity 2.2 : Subsystem List</strong></caption>
  <tr>
    <th>SL. No.</th>
    <th>Subsystem</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Coin Handling System</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Coin Sorting System</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Counting &amp; Interface Unit</td>
  </tr>
</table>


<table border="1" cellspacing="0" cellpadding="8">
  <tr>
    <th>Subsystem 1</th>
    <th>Subsystem 2</th>
    <th>Subsystem 3</th>
  </tr>
  <tr>
    <td><strong>Spatial</strong></td>
    <td>Coins move from hopper/feeder</td>
    <td>Coins reach counting sensor</td>
  </tr>
  <tr>
    <td><strong>Data</strong></td>
    <td>Detect coin entry</td>
    <td>Send count data to display</td>
  </tr>
</table>
<table border="1" cellspacing="0" cellpadding="8">
  <tr>
    <th>Subsystem 2</th>
    <th>Subsystem 1</th>
    <th>Subsystem 3</th>
  </tr>
  <tr>
    <td><strong>Data</strong></td>
    <td>Control coin feed if jam occurs</td>
    <td>Update count and value</td>
  </tr>
  <tr>
    <td><strong>Material</strong></td>
    <td>Coins supply continously</td>
    <td>Final coin count recorded</td>
  </tr>
</table>
<table border="1" cellspacing="0" cellpadding="8">
  <tr>
    <th>Subsystem 3</th>
    <th>Subsystem 1</th>
    <th>Subsystem 2</th>
  </tr>
  <tr>
    <td><strong>Spatial</strong></td>
    <td>Hopper aligned with sorter</td>
    <td>Sorting gates positioned correctly</td>
  </tr>
  <tr>
    <td><strong>Data</strong></td>
    <td>Starts/stops coin feed</td>
    <td>Adjust sorting operation</td>
  </tr>
</table>









