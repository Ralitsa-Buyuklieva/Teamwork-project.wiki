<div align="center"> 
<table style="width:100%">
  <tr>
    <td>ID</td>
    <td>TITLE</td>
    <td>NUMBER OF TESTS TO COVER</td>
    <td>NOTES</td>
  </tr>
  <tr>
    <td>R1</td>
    <td>The system shall allow the user to calculate parking cost for current or future date. Calculations for past period shall not be supported.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R2</td>
    <td>The system shall require from the user to insert the following data:</td>
    <td></td>
    <td>Refer to SRS document chapter 3.2 Functions</td>
  </tr>
  <tr>
    <td>R3</td>
    <td>For ‘Short-Term parking’ lot, Cost = 2$ if  Leaving date and time - Entry date and time less or equal to 1 hour.'</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R4</td>
    <td>For ‘Short-Term parking’ lot, Cost = (2 + X)$ if 11.5 hours >= Leaving date and time - Entry date and time >= 1 hours, where ’X’ is number of started half hours (30 minutes).</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R5</td>
    <td>For ‘Short-Term parking’ lot, Cost = 24$ if 24 hours >= Leaving date and time - Entry date and time > 11.5 hours.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R6</td>
    <td>For ‘Short-Term parking’ lot, Cost = (24 + 24*X)$, where ’X’ is number of started days (24 hours) after the first day.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R7</td>
    <td>For ‘Economy parking’ lot, Cost = (2*X)$ if 4 hours >= Leaving date and time - Entry date and time, where ’X’ is number of hours.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R8</td>
    <td>For ‘Economy parking’ lot, Cost = (9*X)$ if 120 hours >= Leaving date and time - Entry date and time > 4 hours, where ’X’ is number of started days (24 hours).</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R9</td>
    <td>For ‘Economy parking’ lot, Cost = 54$ if 168 hours > Leaving date and time - Entry date and time > 120 hours.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R10</td>
    <td>For ‘Economy parking’ lot, Cost = (54 + 9*X)$, where ’X’ is number of started days (24 hours) after the first week.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R11</td>
    <td>For ‘Long-Term Surface parking’ lot, Cost = (2*X)$ if 4 hours >= Leaving date and time - Entry date and time, where ’X’ is number of hours.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R12</td>
    <td>For ‘Long-Term Surface parking’ lot, Cost = (10*X)$ if 120 hours >= Leaving date and time - Entry date and time > 4 hours, where ’X’ is number of started days (24 hours).</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R13</td>
    <td>For ‘Long-Term Surface parking’ lot, Cost - 60$ if 168 hours > Leaving date and time - Entry date and time > 120 hours.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R14</td>
    <td>For ‘Long-Term Surface parking’ lot, Cost = (60 + 10*X)$, where ’X’ is number of started days (24 hours) after the first week.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R15</td>
    <td>For ‘Long-Term Garage parking’ lot, Cost = (2*X)$ hours if 6 hours >= Leaving date and time - Entry date and time, where ’X’ is number of hours.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R16</td>
    <td>For ‘Long-Term Garage parking’ lot, Cost = (13*X)$ if 120 hours >= Leaving date and time - Entry date and time > 6 hours, where ’X’ is number of started days (24 hours).</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R17</td>
    <td>For ‘Long-Term Garage parking’ lot, Cost - 78$ if 168 hours > Leaving date and time - Entry date and time > 120 hours.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R18</td>
    <td>For ‘Long-Term Garage parking’ lot, Cost = (78 + 13*X)$, where ’X’ is number of started days (24 hours) after the first week.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R19</td>
    <td>For ‘Valet parking’ lot, Cost = 12$ if Leaving date and time - Entry date and time less than or equal to 5 hours.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R20</td>
    <td>For ‘Valet parking’ lot, Cost = (18*X)$ if Leaving date and time - Entry date and time > 24 hours, where ’X’ is number of started days (1 day = 24 hours).</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R21</td>
    <td>For ‘Valet parking’ lot, Cost = (18 + 18*X)$,  where ’X’ is number of started days (24 hours) after the first day.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R22</td>
    <td>For invalid date inputs the system shall introduce the following message:
‘ERROR! ENTER A CORRECTLY FORMATTED DATE’
</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R23</td>
    <td>If Leaving time/date is before entry time/date inputs the system shall introduce the following message:
‘ERROR! YOUR EXIT DATE OR TIME IS BEFORE YOUR ENTRY DATE OR TIME’
</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R24</td>
    <td>The system shall always introduce the following information for entry and leaving dates:
‘Please do not use military time increments in the calculator. Doing so will result in inaccurate estimates.’
</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R25</td>
    <td>If customer fills in the same values for entry and leaving date and time the system shall introduce cost = 0$.</td>
    <td></td>
    <td></td>
  </tr>
</table>
</div>