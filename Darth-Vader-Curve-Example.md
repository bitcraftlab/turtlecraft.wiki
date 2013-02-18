
# Darth Vader Curve Example

## The Dark Side of Mathematical Embroidery

The [Darth Vader Curve](www.wolframalpha.com/input/?i=Darth+Vader‐like+curve) is the most evil of functions.  
(Well, maybe not as evil as [this one](http://www.wolframalpha.com/input/?i=Adolf+Hitler+curve))

**WARNING:** 

**This function was provided by WOLFRAM ALPHA.  
Applying this function inappropriately may infringe upon copyrights of Lucas Arts and Wolfram Science.  
Use at your own risk!**

### How to stitchify it

To create a hand embroidery version of the Darth Vader Curve you use the function to control the position of the crafty turtle.  
This is what you get:

![Darth Vader Curve](darth-vader-curve-example.png)

The **TurtleCraft** source code is even more evil than the Dark Lord himself:

    
    // Darth Vader Curve
    // (http://www.wolframalpha.com/input/?i=Darth+Vader+Curve)
    
    // Math functions
    sin = Math.sin;
    cos = Math.cos;
    PI = Math.PI;
    sqrt = Math.sqrt;
    theta = function(t) {
      return t > 0 ? 1 : 0; 
    };
    sgn = function(t) {
      return t ? t < 0 ? -1 : 1 : 0;
    };
    
    // Darth Vader Curve
    function fx(t) {
      return ((-58/7 * sin(14/9 - 16 * t) - 61/11 * sin(14/9 - 12 * t) - 
      43/8 * sin(3/2 - 10 * t) - 108/7 * sin(11/7 - 8 * t) - 
      193/9 * sin(14/9 - 6 * t) - 53/4 * sin(4/3 - 5 * t) + 
      18741/4 * sin(t + 11/7) + 356/5 * sin(2 * t + 47/10) + 
    	359/5 * sin(3 * t + 11/7) + 659/47 * sin(4 * t + 33/7) + 
    	237/7 * sin(7 * t + 11/7) + 445/7 * sin(9 * t + 8/5) + 
    	147/5 * sin(11 * t + 8/5) + 13/2 * sin(13 * t + 3/2) + 
    	14/9 * sin(14 * t + 9/7) + 3/4 * sin(15 * t + 3/5) - 
    	3448/7) * theta(75 * PI - t) * theta(t - 
    	71 * PI) + (18175/9 * sin(t + 11/7) + 35/3 * sin(2 * t + 14/9) + 
    	1195/6 * sin(3 * t + 11/7) + 199/22 * sin(4 * t + 11/7) + 
    	16851/7) * theta(71 * PI - t) * theta(t - 
    	67 * PI) + (-27/5 * sin(14/9 - 8 * t) - 23/3 * sin(17/11 - 6 * t) - 
    	39/5 * sin(14/9 - 4 * t) + 12163/6 * sin(t + 11/7) + 
    	89/5 * sin(2 * t + 11/7) + 595/3 * sin(3 * t + 11/7) + 
    	367/5 * sin(5 * t + 11/7) + 116/3 * sin(7 * t + 11/7) - 
    	19148/5) * theta(67 * PI - t) * theta(t - 
    	63 * PI) + (-881/7 * sin(14/9 - 16 * t) - 277/4 * sin(14/9 - 12 * t) - 
    	117 * sin(11/7 - 11 * t) - 166 * sin(11/7 - 10 * t) - 
    	624/7 * sin(11/7 - 9 * t) - 713/5 * sin(11/7 - 4 * t) - 
    	353/5 * sin(11/7 - 3 * t) - 13/5 * sin(11/7 - 2 * t) + 
    	199/4 * sin(t + 11/7) + 18/5 * sin(5 * t + 37/8) + 
    	437/10 * sin(6 * t + 8/5) + 155/12 * sin(7 * t + 5/3) + 
    	23/12 * sin(8 * t + 13/6) + 121/8 * sin(13 * t + 14/3) + 
    	760/9 * sin(14 * t + 8/5) + 75/4 * sin(15 * t + 14/9) + 
    	797/7 * sin(17 * t + 8/5) - 5461/8) * theta(63 * PI - t) * theta(t - 
    	59 * PI) + (-81/2 * sin(3/2 - 6 * t) - 209/16 * sin(13/14 - 4 * t) - 
    	103/5 * sin(9/8 - 2 * t) + 24415/7 * sin(t + 11/7) + 
    	1571/3 * sin(3 * t + 11/7) + 463/4 * sin(5 * t + 11/7) + 
    	428/7 * sin(7 * t + 11/7) + 172/9 * sin(8 * t + 11/8) + 
    	95/3 * sin(9 * t + 3/2) + 284/7 * sin(10 * t + 37/8) - 
    	10097/33) * theta(59 * PI - t) * theta(t - 
    	55 * PI) + (-172/3 * sin(11/7 - 13 * t) - 807/7 * sin(11/7 - 9 * t) + 
    	864/5 * sin(t + 11/7) + 6045/7 * sin(2 * t + 11/7) + 
    	136/3 * sin(3 * t + 14/9) + 25/6 * sin(4 * t + 30/7) + 
    	657/8 * sin(5 * t + 11/7) + 8218/33 * sin(6 * t + 11/7) + 
    	617/5 * sin(7 * t + 33/7) + 199/2 * sin(8 * t + 11/7) + 
    	7744/29 * sin(10 * t + 11/7) + 235/4 * sin(11 * t + 14/9) + 
    	335/6 * sin(12 * t + 33/7) + 683/5 * sin(14 * t + 33/7) + 
    	42 * sin(15 * t + 11/7) + 285/8 * sin(16 * t + 11/7) + 
    	280/31 * sin(17 * t + 47/10) + 427/4 * sin(18 * t + 11/7) + 
    	282/5 * sin(19 * t + 11/7) + 32/5 * sin(20 * t + 14/3) + 
    	17 * sin(21 * t + 11/7) - 2441/4) * theta(55 * PI - t) * theta(t - 
    	51 * PI) + (-173/3 * sin(20/13 - 8 * t) - 80/3 * sin(2/5 - 4 * t) + 
    	5601/5 * sin(t + 11/7) + 173/8 * sin(2 * t + 3/4) + 
    	1608/7 * sin(3 * t + 19/13) + 372/5 * sin(5 * t + 9/7) + 
    	155/7 * sin(6 * t + 3/4) + 361/4 * sin(7 * t + 3/2) + 
    	1373/28 * sin(9 * t + 14/3) + 122/5 * sin(10 * t + 35/8) + 
    	179/10 * sin(11 * t + 29/7) + 147/10 * sin(12 * t + 12/5) + 
    	53/4 * sin(13 * t + 13/6) + 83/5 * sin(14 * t + 17/10) - 
    	5417/8) * theta(51 * PI - t) * theta(t - 
    	47 * PI) + (-249/10 * sin(13/9 - 6 * t) - 2573/7 * sin(11/7 - 4 * t) - 
    	76/3 * sin(14/9 - t) + 2069/4 * sin(2 * t + 11/7) + 
    	6079/9 * sin(3 * t + 11/7) + 1049/9 * sin(5 * t + 11/7) + 
    	2623/46 * sin(7 * t + 8/5) + 39/2 * sin(8 * t + 3/2) + 
    	79/2 * sin(9 * t + 14/3) + 91/5 * sin(10 * t + 33/7) + 
    	99/4 * sin(11 * t + 8/5) + 30058/9) * theta(47 * PI - t) * theta(t - 
    	43 * PI) + (-535/17 * sin(14/9 - 10 * t) - 
    	1566/7 * sin(11/7 - 4 * t) + 1435/8 * sin(t + 8/5) + 
    	2383/9 * sin(2 * t + 8/5) + 2861/5 * sin(3 * t + 8/5) + 
    	145/3 * sin(5 * t + 11/7) + 297/7 * sin(6 * t + 8/5) + 
    	26/5 * sin(7 * t + 25/6) + 791/10 * sin(8 * t + 13/8) + 
    	51/5 * sin(9 * t + 32/7) + 265/6 * sin(11 * t + 8/5) + 
    	20/3 * sin(12 * t + 9/2) - 31695/7) * theta(43 * PI - t) * theta(t - 
    	39 * PI) + (-151/7 * sin(6/7 - 7 * t) + 7955/2 * sin(t + 5/3) + 
    	411/8 * sin(2 * t + 1/9) + 4576/15 * sin(3 * t + 11/6) + 
    	107/5 * sin(4 * t + 17/5) + 110/9 * sin(5 * t + 63/31) + 
    	55/9 * sin(6 * t + 18/5) - 4994/7) * theta(39 * PI - t) * theta(t - 
    	35 * PI) + (3476/5 * sin(t + 4/3) + 433/5 * sin(2 * t + 25/6) + 
    	579/7 * sin(3 * t + 5/3) + 113/5 * sin(4 * t + 23/5) + 
    	6084/5) * theta(35 * PI - t) * theta(t - 
    	31 * PI) + (-619/7 * sin(9/7 - 3 * t) + 802 * sin(t + 37/8) + 
    	421/5 * sin(2 * t + 11/7) - 23264/9) * theta(31 * PI - t) * theta(t - 
    	27 * PI) + (-71/4 * sin(7/9 - 9 * t) - 289/9 * sin(6/7 - 8 * t) - 
    	922/3 * sin(1/10 - 3 * t) - 3601/36 * sin(5/4 - 2 * t) + 
    	30703/7 * sin(t + 1) + 706/9 * sin(4 * t + 5/6) + 
    	265/14 * sin(5 * t + 11/5) + 278/9 * sin(6 * t + 1/8) + 
    	341/10 * sin(7 * t + 4/5) - 605) * theta(27 * PI - t) * theta(t - 
    	23 * PI) + (10764/7 * sin(t + 40/9) + 519/4 * sin(2 * t + 28/11) + 
    	707/4 * sin(3 * t + 27/7) + 685/14 * sin(4 * t + 21/10) + 
    	355/7 * sin(5 * t + 11/3) + 128/3 * sin(6 * t + 7/5) + 
    	96/5 * sin(7 * t + 29/9) + 272/9 * sin(8 * t + 18/17) + 
    	71/8 * sin(9 * t + 16/5) + 127/7 * sin(10 * t + 4/7) + 
    	71/9 * sin(11 * t + 30/7) + 46/3 * sin(12 * t + 2/7) - 
    	3661/6) * theta(23 * PI - t) * theta(t - 
    	19 * PI) + (-115/7 * sin(1/7 - 13 * t) - 462/13 * sin(1/6 - 9 * t) - 
    	353/3 * sin(6/5 - 7 * t) - 6463/6 * sin(5/6 - 2 * t) + 
    	340/3 * sin(8 * t) + 22885/12 * sin(t + 6/5) + 
    	443/7 * sin(3 * t + 19/5) + 295/14 * sin(4 * t + 5/2) + 
    	1466/7 * sin(5 * t + 27/10) + 288/5 * sin(6 * t + 13/4) + 
    	265/8 * sin(10 * t + 16/7) + 60/7 * sin(11 * t + 21/5) + 
    	930/19 * sin(12 * t + 16/7) - 5475/8) * theta(19 * PI - 
    	t) * theta(t - 15 * PI) + (3299/2 * sin(t + 7/6) + 
    	377/5 * sin(2 * t + 7/6) + 139/6 * sin(3 * t + 2/7) + 
    	10166/7) * theta(15 * PI - t) * theta(t - 
    	11 * PI) + (-30228/19 * sin(16/15 - t) + 
    	200/7 * sin(2 * t + 35/12) + 316/9 * sin(3 * t + 7/3) + 
    	178/5 * sin(4 * t + 12/7) + 365/9 * sin(5 * t + 21/5) + 
    	18/7 * sin(6 * t + 11/9) - 20196/7) * theta(11 * PI - t) * theta(t - 
    	7 * PI) + (-257/4 * sin(23/24 - 15 * t) - 2071/4 * sin(1/3 - 3 * t) - 
    	99793/36 * sin(10/9 - 2 * t) + 51290/7 * sin(t + 1) + 
    	6064/9 * sin(4 * t + 3/4) + 2497/5 * sin(5 * t + 16/9) + 
    	2413/8 * sin(6 * t + 11/4) + 5585/21 * sin(7 * t + 1) + 
    	493/3 * sin(8 * t + 5/3) + 859/11 * sin(9 * t + 3/2) + 
    	462/5 * sin(10 * t + 26/7) + 421/4 * sin(11 * t + 2) + 
    	735/8 * sin(12 * t + 5/2) + 63 * sin(13 * t + 8/3) + 
    	425/7 * sin(14 * t + 71/18) - 4853/8) * theta(7 * PI - t) * theta(t - 
    	3 * PI) + (-4027/7 * sin(4/3 - 5 * t) + 55361/7 * sin(t + 1) + 
    	2324/3 * sin(2 * t + 31/16) + 705/7 * sin(3 * t + 11/9) + 
    	2194/11 * sin(4 * t + 26/25) + 977/9 * sin(6 * t + 13/4) + 
    	284 * sin(7 * t + 27/7) + 1026/7 * sin(8 * t + 7/5) + 
    	677/8 * sin(9 * t + 19/7) + 1023/8 * sin(10 * t + 5/9) - 
    	4475/8) * theta(3 * PI - t) * theta(t + 
    	PI)) * theta(sqrt (sgn (sin(t/2))));
    }
    
    function fy(t) {
    	return ((-59 * sin(14/9 - 16 * t) - 5/2 * sin(4/3 - 15 * t) - 
    	466/7 * sin(17/11 - 14 * t) - 14/5 * sin(14/9 - 13 * t) - 
    	265/12 * sin(11/7 - 12 * t) - 185/2 * sin(11/7 - 8 * t) - 
    	38/3 * sin(11/7 - 7 * t) - 2523/8 * sin(11/7 - 6 * t) - 
    	7094/7 * sin(11/7 - 4 * t) - 451/5 * sin(14/9 - 3 * t) + 
    	581/5 * sin(t + 11/7) + 707/6 * sin(2 * t + 8/5) + 
    	289/36 * sin(5 * t + 4/3) + 93/7 * sin(9 * t + 12/7) + 
    	592/9 * sin(10 * t + 13/8) + 137/9 * sin(11 * t + 14/3) - 
    	63797/8) * theta(75 * PI - t) * theta(t - 
    	71 * PI) + (-311/8 * sin(11/7 - 4 * t) - 1619/5 * sin(11/7 - 2 * t) - 
    	471/4 * sin(11/7 - t) + 107/3 * sin(3 * t + 11/7) + 
    	4487/3) * theta(71 * PI - t) * theta(t - 
    	67 * PI) + (-143/6 * sin(11/7 - 6 * t) - 709/10 * sin(11/7 - 4 * t) - 
    	3736/15 * sin(11/7 - 2 * t) + 3961/30 * sin(t + 11/7) + 
    	27/7 * sin(3 * t + 33/7) + 145/6 * sin(5 * t + 33/7) + 
    	52/7 * sin(7 * t + 33/7) + 37/6 * sin(8 * t + 33/7) + 
    	19529/14) * theta(67 * PI - t) * theta(t - 
    	63 * PI) + (-11/5 * sin(14/9 - 17 * t) - 161/20 * sin(14/9 - 16 * t) - 
    	52/7 * sin(11/7 - 12 * t) - 3/2 * sin(3/2 - 11 * t) - 
    	67/10 * sin(14/9 - 10 * t) - 13/6 * sin(14/9 - 4 * t) + 
    	573 * sin(t + 11/7) + 172/19 * sin(2 * t + 33/7) + 
    	185/6 * sin(3 * t + 11/7) + 179/7 * sin(5 * t + 11/7) + 
    	37/9 * sin(6 * t + 11/7) + 79/5 * sin(7 * t + 11/7) + 
    	14/3 * sin(8 * t + 11/7) + 107/7 * sin(9 * t + 8/5) + 
    	7/4 * sin(13 * t + 8/5) + 11/12 * sin(14 * t + 32/7) + 
    	27/10 * sin(15 * t + 8/5) - 4217/3) * theta(63 * PI - t) * theta(t - 
    	59 * PI) + (35/3 * sin(t + 33/7) + 550/9 * sin(2 * t + 47/10) + 
    	255/4 * sin(3 * t + 17/11) + 979/6 * sin(4 * t + 14/9) + 
    	245/9 * sin(5 * t + 3/2) + 101/4 * sin(6 * t + 17/11) + 
    	820/11 * sin(7 * t + 3/2) + 437/7 * sin(8 * t + 3/2) + 
    	339/7 * sin(9 * t + 14/3) + 75/4 * sin(10 * t + 3/2) - 
    	17567/5) * theta(59 * PI - t) * theta(t - 
    	55 * PI) + (-25/4 * sin(11/7 - 19 * t) - 621/5 * sin(11/7 - 5 * t) + 
    	498/5 * sin(t + 11/7) + 11/8 * sin(2 * t + 22/5) + 
    	2609/15 * sin(3 * t + 11/7) + 149/3 * sin(4 * t + 8/5) + 
    	52/5 * sin(6 * t + 14/3) + 271/10 * sin(7 * t + 14/9) + 
    	1112/7 * sin(8 * t + 11/7) + 557/6 * sin(9 * t + 33/7) + 
    	109/8 * sin(10 * t + 14/3) + 403/6 * sin(11 * t + 33/7) + 
    	113/3 * sin(12 * t + 8/5) + 609/8 * sin(13 * t + 11/7) + 
    	11/8 * sin(14 * t + 9/2) + 193/7 * sin(15 * t + 11/7) + 
    	117/10 * sin(16 * t + 11/7) + 204/5 * sin(17 * t + 33/7) + 
    	77/10 * sin(18 * t + 33/7) + 401/20 * sin(20 * t + 33/7) + 
    	56/3 * sin(21 * t + 33/7) - 56953/7) * theta(55 * PI - t) * theta(t - 
    	51 * PI) + (-459/7 * sin(1/8 - 13 * t) - 459/5 * sin(7/5 - 11 * t) + 
    	89/5 * sin(t + 31/15) + 4109/11 * sin(2 * t + 14/3) + 
    	23 * sin(3 * t + 23/8) + 2692/23 * sin(4 * t + 40/9) + 
    	968/13 * sin(5 * t + 9/4) + 1201/6 * sin(6 * t + 11/6) + 
    	1017/5 * sin(7 * t + 9/5) + 5035/8 * sin(8 * t + 14/3) + 
    	1697/9 * sin(9 * t + 23/5) + 996/7 * sin(10 * t + 13/8) + 
    	166 * sin(12 * t + 4/3) + 736/5 * sin(14 * t + 28/27) - 
    	29201/5) * theta(51 * PI - t) * theta(t - 
    	47 * PI) + (7611/8 * sin(t + 11/7) + 2098/3 * sin(2 * t + 11/7) + 
    	4549/5 * sin(3 * t + 11/7) + 3369/5 * sin(4 * t + 33/7) + 
    	484/5 * sin(5 * t + 14/3) + 125/9 * sin(6 * t + 13/8) + 
    	402/5 * sin(7 * t + 23/5) + 267/2 * sin(8 * t + 14/3) + 
    	730/7 * sin(9 * t + 37/8) + 2056/17 * sin(10 * t + 14/3) + 
    	35 * sin(11 * t + 12/7) - 5032) * theta(47 * PI - t) * theta(t - 
    	43 * PI) + (-1233/22 * sin(7/5 - 9 * t) - 566/5 * sin(16/11 - 8 * t) - 
    	733/12 * sin(14/9 - 7 * t) - 919/7 * sin(11/7 - 5 * t) - 
    	3557/3 * sin(14/9 - 3 * t) - 2939/4 * sin(14/9 - 2 * t) + 
    	6148/11 * sin(t + 11/7) + 1185/7 * sin(4 * t + 3/2) + 
    	1600/13 * sin(6 * t + 8/5) + 59/5 * sin(10 * t + 9/7) + 
    	71/9 * sin(11 * t + 13/3) + 164/5 * sin(12 * t + 13/8) - 
    	41799/8) * theta(43 * PI - t) * theta(t - 
    	39 * PI) + (-117/5 * sin(4/5 - 6 * t) - 145/4 * sin(5/4 - 4 * t) - 
    	1311/7 * sin(7/5 - 2 * t) + 15551/10 * sin(t + 1/9) + 
    	518 * sin(3 * t + 1/5) + 679/17 * sin(5 * t + 2/5) + 
    	259/6 * sin(7 * t + 5/6) - 9484/7) * theta(39 * PI - t) * theta(t - 
    	35 * PI) + (-130/7 * sin(9/8 - 4 * t) - 427/4 * sin(24/25 - 3 * t) - 
    	3332/3 * sin(9/7 - t) + 932/19 * sin(2 * t + 30/7) - 
    	32269/6) * theta(35 * PI - t) * theta(t - 
    	31 * PI) + (-1119/13 * sin(10/9 - 3 * t) - 
    	1386/17 * sin(4/3 - 2 * t) - 4103/4 * sin(9/7 - t) - 
    	46877/9) * theta(31 * PI - t) * theta(t - 
    	27 * PI) + (-7485/4 * sin(5/9 - t) + 1909/9 * sin(2 * t + 34/9) + 
    	2861/4 * sin(3 * t + 23/5) + 11/2 * sin(4 * t + 7/2) + 
    	111/8 * sin(5 * t + 12/7) + 511/8 * sin(6 * t + 16/15) + 
    	180/7 * sin(7 * t + 11/4) + 279/4 * sin(8 * t + 17/5) + 
    	76/5 * sin(9 * t + 81/20) - 16919/11) * theta(27 * PI - 
    	t) * theta(t - 23 * PI) + (-71/13 * sin(1/2 - 11 * t) - 
    	119/6 * sin(17/16 - 6 * t) - 292/7 * sin(10/7 - 5 * t) - 
    	64/13 * sin(3/5 - 3 * t) - 1493/3 * sin(2/7 - t) + 
    	1883/8 * sin(2 * t + 7/6) + 171/7 * sin(4 * t + 32/9) + 
    	251/25 * sin(7 * t + 1) + 35/2 * sin(8 * t + 16/7) + 
    	117/10 * sin(9 * t + 15/4) + 43/9 * sin(10 * t + 29/8) + 
    	43/9 * sin(12 * t + 20/13) - 65269/8) * theta(23 * PI - 
    	t) * theta(t - 19 * PI) + (-174/5 * sin(4/7 - 8 * t) - 
    	4532/23 * sin(5/6 - 6 * t) + 36005/17 * sin(t + 25/9) + 
    	2164/5 * sin(2 * t + 35/9) + 1376/5 * sin(3 * t + 13/7) + 
    	1164/5 * sin(4 * t + 28/9) + 277/3 * sin(5 * t + 19/5) + 
    	539/4 * sin(7 * t + 3/10) + 839/12 * sin(9 * t + 26/9) + 
    	23/5 * sin(10 * t + 8/3) + 901/22 * sin(11 * t + 11/5) + 
    	163/5 * sin(12 * t + 5/9) + 135/7 * sin(13 * t + 9/2) - 
    	11569/2) * theta(19 * PI - t) * theta(t - 
    	15 * PI) + (-5801/5 * sin(5/11 - t) + 171/7 * sin(2 * t + 21/5) + 
    	782/9 * sin(3 * t + 17/4) - 7576/5) * theta(15 * PI - t) * theta(t - 
    	11 * PI) + (-34/3 * sin(1 - 4 * t) - 838/7 * sin(1/2 - 2 * t) + 
    	7788/7 * sin(t + 2/5) + 1055/7 * sin(3 * t + 11/7) + 
    	219/10 * sin(5 * t + 19/5) + 194/7 * sin(6 * t + 49/11) - 
    	7441/5) * theta(11 * PI - t) * theta(t - 
    	7 * PI) + (-209/2 * sin(5/6 - 8 * t) + 58085/14 * sin(t + 21/8) + 
    	5813/3 * sin(2 * t + 26/7) + 25709/7 * sin(3 * t + 10/7) + 
    	6831/8 * sin(4 * t + 9/4) + 3693/10 * sin(5 * t + 38/13) + 
    	6453/7 * sin(6 * t + 30/7) + 1996/11 * sin(7 * t + 16/5) + 
    	3541/22 * sin(9 * t + 5/4) + 2263/29 * sin(10 * t + 35/18) + 
    	4279/46 * sin(11 * t + 1/5) + 523/4 * sin(12 * t + 21/5) + 
    	326/7 * sin(13 * t + 21/8) + 396/7 * sin(14 * t + 21/5) + 
    	1446/17 * sin(15 * t + 2/3) + 1971/5) * theta(7 * PI - t) * theta(t - 
    	3 * PI) + (-938/5 * sin(8/9 - 7 * t) + 26701/4 * sin(t + 18/7) + 
    	8911/33 * sin(2 * t + 7/2) + 4615/6 * sin(3 * t + 32/7) + 
    	18102/23 * sin(4 * t + 12/5) + 1129/7 * sin(5 * t + 13/4) + 
    	473/7 * sin(6 * t + 10/7) + 671/7 * sin(8 * t + 1/14) + 
    	7/4 * sin(9 * t + 9/2) + 491/9 * sin(10 * t + 29/14) - 
    	19490/3) * theta(3 * PI - t) * theta(t + 
    	PI)) * theta(sqrt(sgn(sin(t/2))));
    }
    
    // distance between two points
    function dist(x0, y0, x1, y1) {
      var dx = x1-x0;
      var dy = y1-y0;
      return sqrt(dx*dx + dy*dy);
    }
    
    // params
    var step = 1/50;
    var size = 300;
    
    // plot the function
    var x0, y0, x1, y1;
    for(var t = 0; t < 76 * PI; t += step) {
      x0 = x1;
      y0 = y1;
      x1 = size + size * fx(t) / 10000;
      y1 = size - size * fy(t) / 10000;
      if( t === 0 || dist(x0, y0, x1, y1) > 2 * size * step) {
        moveTo(x1, y1);
      } else {
        lineTo(x1, y1);
      }
    
    }


You can play with it [here](http://bitcraftlab.github.com/turtlecraft/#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).

### Controlling the Stitch Size

Note that the size of the stitches depends on the speed of the curve.  
If you want to make sure that each stitch has a minimum size, you can modify the code of the loop like this:

    // params
    var step = 1/50;
    var size = 300;
    var dmin = 3;
    
    // plot the function
    var x0, y0, x1, y1, d;
    for(var t = 0; t < 76 * PI; t += step) {
      x1 = size + size * fx(t) / 10000;
      y1 = size - size * fy(t) / 10000;
      d = dist(x0, y0, x1, y1);
      if( t === 0 || d > 2 * size * step) {
        moveTo(x1, y1);
        x0 = x1;
        y0 = y1;
      } else if(d > dmin) {
        lineTo(x1, y1);
        x0 = x1;
        y0 = y1;
      }
    }



As a result you'll get a slightly more **well-behaved version of Darth Vader**:

![Darth Vader Curve](darth-vader-curve-example-wellbehaved.png)

You can play with it [here](http://bitcraftlab.github.com/turtlecraft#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).

