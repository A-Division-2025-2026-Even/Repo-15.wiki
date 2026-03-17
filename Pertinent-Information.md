<!DOCTYPE html>
<html>
<head>
    <title>Coin Sorting System</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
        }
        h2 {
            text-align: center;
        }
        table {
            border-collapse: collapse;
            width: 95%;
            margin: auto;
        }
        th, td {
            border: 1px solid black;
            padding: 10px;
            text-align: center;
        }
        th {
            background-color: #e6e6e6;
        }
        tr:hover {
            background-color: #f5f5f5;
        }
        a {
            color: blue;
            text-decoration: none;
        }
        .content {
            margin-top: 30px;
            width: 90%;
            margin-left: auto;
            margin-right: auto;
            font-size: 16px;
            line-height: 1.6;
        }
    </style>
</head>
<body>

<h2>Coin Sorting System Components</h2>

<table>
    <tr>
        <th>Sl. No.</th>
        <th>Electronics Components</th>
        <th>Mechanical Components</th>
        <th>Mechanism / Working Principle</th>
        <th>Links</th>
    </tr>

    <tr>
        <td>1</td>
        <td>Arduino Uno, IR Sensor</td>
        <td>Hopper, Inclined Track</td>
        <td>Coins fall from hopper and move along a sloped track using gravity</td>
        <td><a href="https://example.com/hopper">View</a></td>
    </tr>

    <tr>
        <td>2</td>
        <td>IR Break Beam Sensor</td>
        <td>Coin Guide Path</td>
        <td>Sensor detects each coin passing and sends signal to controller</td>
        <td><a href="https://example.com/ir-sensor">View</a></td>
    </tr>

    <tr>
        <td>3</td>
        <td>RGB Color Sensor / Camera</td>
        <td>Sorting Gates</td>
        <td>Color/size of coin is detected and classified</td>
        <td><a href="https://example.com/color-sensor">View</a></td>
    </tr>

    <tr>
        <td>4</td>
        <td>Servo Motor, LCD Display</td>
        <td>Collection Boxes</td>
        <td>Servo directs coins into correct bins and display shows count</td>
        <td><a href="https://example.com/servo">View</a></td>
    </tr>

</table>

<div class="content">
    <h3>About the System</h3>
    <p>
        The Coin Sorting System is an automated setup designed to classify and sort coins based on their physical characteristics 
        such as size and color. The system uses a combination of electronic components like sensors, microcontrollers, and actuators 
        along with mechanical structures like tracks and collection bins.
    </p>

    <p>
        Initially, coins are fed into a hopper and allowed to roll down an inclined track using gravity. As each coin passes through 
        the detection area, sensors such as IR and color sensors analyze the coin. Based on the detected properties, a microcontroller 
        processes the data and controls a servo motor to direct the coin into the appropriate collection box.
    </p>

    <p>
        This system is useful in applications like vending machines, banks, and automated kiosks where quick and accurate coin sorting 
        is required.
    </p>
</div>

</body>
</html>