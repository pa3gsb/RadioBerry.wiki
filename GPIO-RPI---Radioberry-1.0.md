# GPIO Assignemnts

##  Pay attention 
###  Running the radioberry with pihpsdr, setting up GPIO in pihpsdr can not use the listed GPIO-pins!


FPGA Programming (Upload firmware)
<table style="width:100%">
  <tr>
    <th>Fysical Pin</th>
    <th>WiringPI</th> 
    <th>BCM</th>
    <th>GPIO-Mode</th>
    <th>FPGA Netname - Pin</th>
  </tr>
  <tr>
    <td>15</td>
    <td>03</td> 
    <td>22</td>
    <td>Input</td>
    <td>FPGA_CONF_DONE - 92</td>
  </tr>
  <tr>
    <td>37</td>
    <td>25</td> 
    <td>26</td>
    <td>Input</td>
    <td>FPGA_NSTATUS - 9</td>
  </tr>
  <tr>
    <td>13</td>
    <td>02</td> 
    <td>27</td>
    <td>Output</td>
    <td>FPGA_NCONFIG - 14</td>
  </tr>
  <tr>
    <td>33</td>
    <td>23</td> 
    <td>13</td>
    <td>Output</td>
    <td>FPGA_DATA[0] - 13</td>
  </tr>
  <tr>
    <td>18</td>
    <td>05</td> 
    <td>24</td>
    <td>Output</td>
    <td>FPGA_DCLK - 12</td>
  </tr>

</table>


Data control flow Radioberry - RPI 
<table style="width:100%">
  <tr>
    <th>Fysical Pin</th>
    <th>WiringPI</th> 
    <th>BCM</th>
    <th>GPIO-Mode</th>
    <th>FPGA Netname - Pin</th>
	<th>Control Function</th>
  </tr>
  <tr>
    <td>33</td>
    <td>23</td> 
    <td>13</td>
    <td>Input</td>
    <td>rx1_FIFOEmpty - 13</td>
	<td>rx1_FIFO_Empty</td>
  </tr>
  <tr> <td colspan = 6>SPI @ RPI is implemented as master. Starting SPI transfer only if RX data is available. This pin tells the RPI the availability receiver channel 1 data</td> </tr>
  <tr>
    <td>36</td>
    <td>27</td> 
    <td>16</td>
    <td>Input</td>
    <td>rx2_FIFOEmpty - 33</td>
	<td>rx2_FIFO_Empty</td>
  </tr>
  <tr> <td colspan = 6>SPI @ RPI is implemented as master. Starting SPI transfer only if RX data is available. This pin tells the RPI the availability receiver channel 2 data</td> </tr>
 <tr>
    <td>38</td>
    <td>28</td> 
    <td>20</td>
    <td>Input</td>
    <td>txFIFOFull - 32</td>
	<td>txFIFOFull</td>
  </tr>
  <tr> <td colspan = 6>SPI @ RPI is implemented as master. Starting SPI transfer only if TX data can be received by firmware. This pin tells the RPI the possibility to add transmit data</td> </tr>
</table>


Data SPI flow Radioberry - RPI 
<table style="width:100%">
  <tr>
    <th>Fysical Pin</th>
    <th>WiringPI</th> 
    <th>BCM</th>
    <th>GPIO-Mode</th>
    <th>FPGA Netname - Pin</th>
	<th>Control Function</th>
  </tr>
  <tr>
    <td>19</td>
    <td>12</td> 
    <td>10</td>
    <td>Output</td>
    <td>spi_mosi - 49</td>
	<td>FPGA_MOSI_SPI0</td>
  </tr>
  <tr>
    <td>21</td>
    <td>13</td> 
    <td>9</td>
    <td>Input</td>
    <td>spi_miso - 46</td>
	<td>FPGA_MISO_SPI0</td>
  </tr>  
  <tr>
    <td>23</td>
    <td>14</td> 
    <td>11</td>
    <td>Output</td>
    <td>spi_sck - 44</td>
	<td>FPGA_SCLK_SPI0</td>
  </tr> 
 <tr>
    <td>24</td>
    <td>10</td> 
    <td>8</td>
    <td>Output</td>
    <td>spi_ce[0] - 43</td>
	<td>FPGA_CE0_SPI0</td>
  </tr> 
 <tr>
    <td>26</td>
    <td>11</td> 
    <td>7</td>
    <td>Output</td>
    <td>spi_ce[1] - 42</td>
	<td>FPGA_CE1_SPI0</td>
  </tr> 

</table>

Radio control Radioberry - RPI 
<table style="width:100%">
  <tr>
    <th>Fysical Pin</th>
    <th>WiringPI</th> 
    <th>BCM</th>
    <th>GPIO-Mode</th>
    <th>FPGA Netname - Pin</th>
	<th>Control Function</th>
  </tr>
  <tr>
    <td>35</td>
    <td>24</td> 
    <td>19</td>
    <td>Input</td>
    <td>key_dash_rpi - 39</td>
	<td>Keyer DASH</td>
  </tr>
  <tr>
    <td>12</td>
    <td>1</td> 
    <td>18</td>
    <td>Input</td>
    <td>key_dot_rpi - 50</td>
	<td>Keyer DOT</td>
  </tr>
  <tr>
    <td>40</td>
    <td>29</td> 
    <td>21</td>
    <td>Output</td>
    <td>ptt_in - 31</td>
	<td>PTT - Transmit</td>
  </tr>
  <tr>
    <td>11</td>
    <td>0</td> 
    <td>17</td>
    <td>Input</td>
    <td>cw_ptt - 51</td>
	<td>PTT - Transmit controlled via CW (Break-in mode)</td>
  </tr>
  
</table>

