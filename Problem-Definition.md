<!DOCTYPE html>
<html>
<head>
    <title>Coin Sorting Table</title>
    <style>
        body {
            margin: 0;
            background: #1e1e1e;
            font-family: Arial, sans-serif;
            color: #e0e0e0;
        }

        .container {
            width: 95%;
            margin: 40px auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed; /* ensures proper alignment */
        }

        th, td {
            padding: 20px;
            text-align: left;
            vertical-align: top;
            border-bottom: 1px solid #333;
            word-wrap: break-word; /* prevents overflow */
        }

        th {
            font-size: 20px;
            border-bottom: 1px solid #555;
        }

        td {
            font-size: 18px;
            line-height: 1.6;
        }

        tr:hover {
            background-color: #2a2a2a;
        }

        /* Column widths */
        th:nth-child(1), td:nth-child(1) { width: 8%; }
        th:nth-child(2), td:nth-child(2) { width: 22%; }
        th:nth-child(3), td:nth-child(3) { width: 20%; }
        th:nth-child(4), td:nth-child(4) { width: 30%; }
        th:nth-child(5), td:nth-child(5) { width: 20%; }

        a {
            color: #dcdcdc;
            text-decoration: none;
            border-bottom: 1px dotted #888;
            word-break: break-all; /* keeps long links inside */
        }

        a:hover {
            color: #ffffff;
            border-bottom: 1px solid #fff;
        }

        .arrow {
            margin-left: 5px;
        }
    </style>
</head>
<body>

<div class="container">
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
            <td>
                <a href="https://example.com/hopper">
                    https://example.com/hopper <span class="arrow">↗</span>
                </a>
            </td>
        </tr>

        <tr>
            <td>2</td>
            <td>IR Break Beam Sensor</td>
            <td>Coin Guide Path</td>
            <td>Sensor detects each coin passing and sends signal to controller</td>
            <td>
                <a href="https://example.com/ir-sensor">
                    https://example.com/ir-sensor <span class="arrow">↗</span>
                </a>
            </td>
        </tr>

        <tr>
            <td>3</td>
            <td>RGB Color Sensor / Camera</td>
            <td>Sorting Gates</td>
            <td>Color/size of coin is detected and classified</td>
            <td>
                <a href="https://example.com/color-sensor">
                    https://example.com/color-sensor <span class="arrow">↗</span>
                </a>
            </td>
        </tr>

        <tr>
            <td>4</td>
            <td>Servo Motor, LCD Display</td>
            <td>Collection Boxes</td>
            <td>Servo directs coins into correct bins and display shows count</td>
            <td>
                <a href="https://example.com/servo">
                    https://example.com/servo <span class="arrow">↗</span>
                </a>
            </td>
        </tr>

    </table>
</div>

</body>
</html>