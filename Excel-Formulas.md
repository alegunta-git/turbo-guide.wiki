### Investment : PMT , PPMT , PV, FV , RATE , NPER , NPV , XNPV, XIRR
* PMT   (10% , 3 , 1000)   -402.11
* PMT   (5%/12 , 60 , 50000)
* PPMT  ( 10% , 1 , 3 , 1000) -302.11 ppmt(10%,2,3,1000) -332
* pv ( 10% , 3 , 1 , -100) 3 nper , 1 ppmt , fv -100
* pv ( 5%/12 , 60 , 1000 ) 5 yrs
* npv( 5% , b4:b7 (values)) + b3 (rate)
* npv ( a1-2% , a2:a7) -5000 , 800 , 950 , 1080 1220 1550
* xnpv ( 5% , c4:c8 , d4:d8)  dates , values
* nper ( 10% , -200 , 1000) Is this for annual rate ???
* nper ( 4%/12 , -1000 , 50000)   monthly rate , pmt , loan
* nper ( 6%/4 , -12000 , 9000 , 5000 , 1)
* rate ( 6 , -200 , 1000 , 0.1) 6 - nper , 200 pmt , 1000 loan , 0.1 guess
* rate ( 60 , -1000 , 50000)   5 yrs * 60 , 1000 pmt , 50000 loan  * 12 * a2
* rate ( 24 , -800 , 0 , 20000 , 1)
* xirr( c4:c8 , d4:d8 , 0.1 )  c4c8 - investment , d4d8 - dates , -10000 , 200 , 400 , 01 Jan to Apr


### Logical :  AND , OR , IF, NOT , TRUE , FALSE
* and ( a1 > 0 , a1 < b1 ) 
* or ( a1 > 0 , a1 < b1) 
* if ( b1 = 0 , "div zero" , a1/b1)
* if ( a1> = 0 , a1 , -a1)
* if (iserror(1/a3) , 1 , 1/a3)
* if ( len(a1)<>0 , 1,0 )
* not ( isblank (b1))
* True()
* False()

### Math : ABS , EXP , FACT , GCD , LCM	 , MOD	 , POWER ,  PRODUCT , QUOTIENT ,SIGN , SQRT , SUM
* abs(-10)
* exp(3)
* gcd ( 1,5) ( 15,25)
* lcm(1,8,12)
* mod ( 6, 4)
* power ( 2 , 5) 
* product(3,6,2,8,5)
* quotient(5,2)    
* sign(9.5)
* sqrt(25)
* sum(a1:a5)(5,6,7,8)   ( b16,b18)
* fact(12)
* factdouble(5)

### Rounding : CEILING ,  COMBIN , EVEN , FLOOR , INT , MROUND , ODD , ROUND , ROUNDDOWN , ROUNDUP , TRUNC
* arabic("iv")
* base (12,2)
* ceiling ( a2, 0.1) 
* combin(6,1)
* decimal("100",2)
* even(23)
* int ( 1009)
* mround(a2 , 0.5) 
* odd(22)
* round(a1,1) -1 , -5 
* rounddown(a1,1)
* roundup( a2 , 2)
* trunc (a1,2) 

