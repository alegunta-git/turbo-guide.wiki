## MS Excel 

**Basic Formulas**
| Category | Examples                                                                                  |
|----------|-------------------------------------------------------------------------------------------|
| Maths    | Mod , Abs , Int , Subtotal , Sum , Sumproduct , Randbetween , Round , Roundup , Rounddown |
| Logical  | IF  , AND , OR , NOT , True , False , Cell , IsError , IsBlank , IsText , IsNumber        |
| Text     | Len , Text , Value , Find , Replace , Trim , Left , Mid , Right                           |
| Dates    | Today , Weekday , Workday ,  Datevalue , Eomonth , Edate , Days360 , year    ,  Month     |
| Lookup   | Lookup , HLookup , Vlookup , Choose , Match , Index , Offset , Indirect                   |
| Finance  | PV  FV RATE NPER  , NPV XNPV  IRR XIRR MIRR                                               |
| Finance  | PMT PPMT IPMT ISPMT CUMIPMT CUMPRINC                                             |
| Finance  | DB DDB VDB SLN SYD NOMINAL EFFECT FVSCHEDULE                                             |

## Investment
* PMT , PPMT , PV, FV , RATE , NPER , NPV , XNPV, XIRR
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

## Interest
* FV, IPMT,ISPMT, IRR , MIRR, NOMINAL,EFFECT , CUMIPMT,CUMPRINC ,FVSCHEDULE	
* fv ( 10% , 3 , 1 , -100 ) 3 nper , 1 pmt
* fv ( 5% / 12 , 60 , -10000)
* fv ( 10% / 4 , 16 , -2000 , 0 , 1 )
* IPMT  (5%/12 , 1, 60, 50000) , IPMT(5%/12 , 2, 60 , 50000)
* ISPMT ( 7.5%/12 , 8 TH MONTH , 2*12 2 YRS, 5000) * -20.833
* irr ( c3:c7 , 0.1) , -1000 , 3000 400 400 300
* mirr ( c3:c7 , 12% , 10% ) finrate reinvstmnt rate
* nominal(12%,12)
* effect(12%,12)
* effect(10%,4)
* CUMIPMT ( 5%/12 , 60 , 50000 , 1 , 12 , 0 ) * CUMIPMT ( 5%/12 , 60 , 50000 , 13,24 ,0)
* CUMPRINC ( 5%/12 , 60 , 50000 , 1 ,12 , 0)  13.24 , 25 TO 36
* fvschedule ( c1 , c2:c4)  100 principal , rate percent

## Depreciation
* DB , DDB, SLN , SYD
* sln ( 10000 , 1000 , 5)
* syd ( 10000 , 1000 , 5 , 1 )
* ddb ( 10000 , 1000 , 5 ,1 )
* db ( 10000 , 5000 , 5,1 ,12)
* vdb ( 10000 , 5000 , 5*12 , 6,12 , 2 , true)

## Logical
* AND , OR , IF, NOT , TRUE , FALSE
* and ( a1 > 0 , a1 < b1 )  , or ( a1 > 0 , a1 < b1) 
* if ( b1 = 0 , "div zero" , a1/b1) ,  if ( a1> = 0 , a1 , -a1) , if (iserror(1/a3) , 1 , 1/a3) ,  if ( len(a1)<>0 , 1,0 )
* not ( isblank (b1)) ,  True() ,  False()

## Math
* ABS , EXP , FACT , GCD , LCM	 , MOD	 , POWER ,  PRODUCT , QUOTIENT ,SIGN , SQRT , SUM
* abs(-10) , exp(3) ,  gcd ( 1,5) ( 15,25)  ,  lcm(1,8,12) ,  mod ( 6, 4) ,  power ( 2 , 5) 
* product(3,6,2,8,5) , quotient(5,2)  , sign(9.5) ,  sqrt(25) ,  sum(a1:a5)(5,6,7,8)   ( b16,b18)
* fact(12) , factdouble(5)

## Rounding 
* CEILING ,  COMBIN , EVEN , FLOOR , INT , MROUND , ODD , ROUND , ROUNDDOWN , ROUNDUP , TRUNC
* arabic("iv") , base (12,2) , combin(6,1) , decimal("100",2) , 
* even(23) , odd(22) , int ( 1009) , ceiling ( a2, 0.1)  , trunc(a1,2)
* mround(a2 , 0.5) , round(a1,1) -1 , -5  , rounddown(a1,1) , roundup( a2 , 2)

## Operators
*  LN , LOG , LOG10 , PI ,ROMAN ,RAND , RANDBETWEEN , MDETERM ,MINVERSE ,MMULT ,MULTINOMIAL
* ln(100) , log10(100) , log(64,2)  ,  rand() * 100 ,  randbetween(10,20)

## Text 
* CLEAN , CODE , CONCATENATE , EXACT , FIND ,LEFT,LEN,LOWER,MID, PROPER , REPLACE , REPT , RIGHT, SEARCH ,  SUBSTITUTE , T , TEXT , TRIM ,UPPER , VALUE
* char(65) , code(a1) 65  , code("2") , exact(a1,b1) ,  len (a1)  , clean( a2) ,  lower(a1) , upper(a1) , proper(a1) , 
*  find("T", a1) , find("t", a2)  ,  find("i", a4 , 4)
* search("T", a1) ,  search("t", a2) ,  , search("i", a3) , search("i", a4,4)
* left ( a1 ) , left (a2,4) , left( a3 , find (" ") , a3-1) | mid(a1,7,1) ,  mid(a2,4,7) ,  mid(a3,3,1) |  right(a1) ,  right(a2,4) , right(a3, )
* concatenate(a2 , " " , b2) ,  replace(a1,7,3,"X") , substitute(a1,"a","X") ,  substitute(a4,"5","6") , substitute(a3,"John","Jane")
* trim( a3) , t(a1), rept("ha",9) 
* text ( a2, "dd/mmm/yyyy') ,  text ( a4, "mm dd yyy") ,  text ( a5, "hh:mm") ,  text ( a6, "0.00") ,  text ( a7, "0.0%") , text ( a9, "$#,####0")
* value("50") , numbervalue("1000") ,  numbervalue("5%")

## Count
* AVERAGE	 AVERAGEA COUNT COUNTA	COUNTBLANK COUNTIF COUNTIFS PERMUT QUARTILE  MAX MIN MODE PERCENTILE PERCENTRANK RANK LARGE	SMALL		
* average (a1:a5) ( 8,7,6,9) ,  averageif(a1:a14,"Wed",b1:b4,5) ,  averageifs(d2:d13, a2:a13,1,b2:b13,"month")
* permut(6,6) ,  mode( a1:a10) , 
* count( a1:a5) ,  counta(a1:a6) ,  countblank(a1:b5) ,  countif(a1:a9, "Wed", "<>wch",1,">01/10",20) ,  countifs(b2:b13,"male", d2:d13 , ">60%")
* max ( a1: a5) , min( a1: a5) , percentile(a1:a6 , 0.2) , percentrank ( a1:a9 , 6.5 , 7.5) ,  quartile ( a1:a7 , 0)   2  ,  
* rank( 5 , a1:a7 , 1) ,  rank( 9 , a1:a7 ) ,  large ( a1:a5 , 3) ,  small ( a1:a5 , 2)

## Time
* TIME,NOW , Timelvalue , HOUR,Minute,SECOND
* now() ,  today() ,  time( 5 , 44 , 3 )  ,  timevalue("2:23 am")
* hour("12:45:10") ,  minute("12:45:10") , second("12:45:10")

## Date
* DATE , DATEDIF , DATEVALUE , DAY , DAYNAME , DAYS360 , EDATE , EOMONTH , MONTH , MONTHNAME 
* NETWORKDAYS , NETWORKDAYS.INTL , TODAY , WEEKDAY , WEEKNUM , WORKDAY,YEAR, YEARFRAC
* date ( 2001, 1 , 2) ,  datedif(d1,d2,"d") ,  datevalue("01/01/2016")  ,  day(a2)   31-may-2020  ,  year(a2) ,  month(a2)
* edate(a1,1)  ( a2,-1) ,  eomonth(a1,9) , (a2,-12) , (a3,0) ,  days360(a1,a2) ,  networkdays(b1.b2 , b3:b5) with Hols ,  networkdays(b1.b2)
* today() ,  weekday(a2) ,  weeknum(a1) ,  workday(b1,25 ) ,  workday(b1,25 , b2:b4) with Hols ,  yearfrac(b1 , b2)

## lookup , address
* Address,AREAS,CHOOSE,COLUMN,COLUMNS,HLOOKUP,HYPERLINK,INDEX,INDIRECT,LOOKUP,MATCH,OFFSET,ROW,ROWS,TRANSPOSE,VLOOKUP
* address(1,1) ,  address(1,1,3) ,  address (row() , col()) ,   areas(c1:e2) ,  areas((c1:e2 , b2:b5))
* transpose(a1:a6) ,  column(c6) ,  columns(b1:e5) ,  row() ,  rows()
* lookup ( f2 , a2:c7) ,  vlookup ( d2 , a:b , 2 , false ) - exact match ,  vlookup ( f2 , a2:c7 , 3 , true )  
* hlookup ( c6 ,  c1 : f3 , 3 , true ) ,  hlookup ( a10  , a2:f6 , 5 , false )
* choose ( a1 , "red" , "blue" , "green")  ,  index ( c1 : c5 , 5) ,  index ( c1 : d5 , 5 , 2 ) ,   sum ( index ( c1 : d5 , 5 , 0)) , offset ( a3,3,1)
* match ( 6 , a1:a6 , 1) ,  match ( "aaaa" , a1:a5 , 0) ,  match ( "?eee" , a1:a5 , 0) ,  match ( "*b" , a1:a5 , 0) , 

## Information
* N,IFNA,ISNA,NA,SHEET,TYPE,CELL,INFO,ERROR.TYPE,IFERROR,ISERR,ISERROR,ISTEXT,ISNONTEXT,ISREF,ISBLANK,ISLOGICAL,ISEVEN,ISODD,ISFORMULA,ISNUMBER
* cell ("address" , a1) ,  cell ("col" , a1) ,  error.type(a1)
* isblank(a1) ,  iserror(559) , iserror("text") ,  iseven(0) (2) ,  isodd(0) (1)
* isformula(a1) ,  islogical(true) , islogical(false) , islogical(text) ,  isna(536) ("text") (#n/a)
* isnontext() ,  isnumber(1) , isnumber("text")  ,  isref(b)  ,  sheet() ,  type(2) , N(10) ,  NA()

## Regression
* INTERCEPT , SLOPE , STEYX
* intercept( g2:g7 , f2:f7 ) known y , known x
* slope( g2:g7 , f2:f7 ) known y , known x
* steyx( g2:g7 , f2:f7 ) known y , known x

## Trends
* FORECAST , GROWTH ,TREND , LINEST ,LOGEST
* forecast ( 7 , g2:g7 , f2:f7)  known x's , known y's    y * a + bx 
* {growth(b2:b5, a2:a5 , a8:a10)}
* {Trend(b2:b5 , a2 : a5 , a8 : a10)}
* linest(b2:b10 , a2:a10 , true , true) 
* logest(b2:b10 , a2:a10 , true , true) 

## Transformation 
* CORREL ,  FISHER , FISHERINV ,  PEARSON , RSQ , STANDARDIZE

## Variance
* VAR, VARP ,  VARA , VARPA
* var( b3:b100 , d3:d100 , f3:f100) ,  var.p( - do -)
* vara( a1:a4) , varp( a1:a4)

## Deviation
* MEDIAN , GEOMEAN , HARMEAN, TRIMMEAN, CONFIDENCE , STDEV , STDEVA,STDEVP,STDEVPA , COVAR , DEVSQ
* confidence.norm ( 0.05 , 0.07 , 100) ,  covar ( a2:a9 , b2:b9) ,  devsq ( a1:a6 )
* geomean( a1:a5) ,  harmean( a1:a5) ,  median( a1:a7 , 12)
* stdev ( b2:b100 , d3:d100  , f3:f100) ,  stdev.p (-do- ) ,  stdeva (a1:a4) ,  trimmean(a1:a10, 15%)

## Summation
* sumif(a2:a9 , "Feb" , c2:c9 , "North") ,  sumifs ( a2:d13 , a2:a13 , 1 , b2:b13 , " ")
* subtotal( 1, c2:c10)  ,  subtotal( 9, c2:c10) ,  sumproduct ( a2:a4 , b2:b4)
* sumsq(a2:a5) 5^2 + 2 ^ 2 + 1 ^ 2 + 3^2 
* sumx2my2(a2:a4,b2:b4) ,  sumx2py2(a2:a4,b2:b4) ,  seriessum(5,1,1,{1,1,11,})

## Conversion
* convert(20.2, "mi","yd") , bind2dec("10") ,  erf(0,1.5) ,  acos(-1) ,  asin(-1)
* degrees(acos(1/sqrt(2)),  degrees(1) ,  radians(50) , pi()

## Probability
* BETAINV,BETADIST,BINOMDIST,CHIDIST,CHIINV,CRITBINOM,EXPONDIST,FDIST,FINV,FREQUENCY,FTEST,GAMMADIST,GAMMAINV,GAMMALN,
* HYPGEOMDIST,LOGINV,LOGNORMDIST,NEGBINOMDIST,NORMDIST,NORMINV,NORMSDIST,NORMSINV,POISSON,PROB,SKEW,TDIST,TINV,TTEST,WEIBULL,ZTEST
* beta.inv( 0.2 , 4 , 5 , 0, 1 )  ,  betadist( 0.4 , 4 , 5 , true , 0 , 1 ) 
* binom.dist( 50 , 100 , 0.5 , false) ,  binom.inv ( 100 , 0.5 , 20% ) ,  binomdist( 10 , 100 , 0.5 , false)
* chidist ( 0.5 , 1 ) ,  chiinv( 2.5 , 1 ) ,  chitest(0.5 ,1 ) 
* correl( a2:a21 , b2:b21) ,   critbinom ( 100 , 0.5 , 20%) ,  
* expon.dist ( 0.5 , 1 , false) ,  f.dist ( 1, 2 , 5 , false) ,  f.test ( a2:a21 , b2:b21) ,  
* finv ( 0.9 , 2 ,5 )  ,  fisher ( 0.9) ,   fisherinv( -0.2)
* gamma ( 0.1) ,  gamma.dist ( 6 ,3 , 2 , false) ,   gamma.inv ( 0.5 ,3 , 2 ) ,  kurt ( a1:a5) ,  loginv ( 0.3 , 2 , 0.2) 
* negbinomdist ( 6 , 12 , 0.5 ) ,  negbinomdist(6,12,0.5,false) 
* norm.inv( 0.6 , 5 , 2) ,  norm.s.dist ( 0.5 , false) ,  norm.s.inv ( 0.25) ,  normdist ( 50 , 40 , 20 , false)
* poisson ( 20 , 25 , false) ,  prob ( a2:a9 , b2:b9 , 3.5) ,  rsq ( a2:a9 , b2:b9) ,  skew ( a1:a15) ,  standard ( 5.5 , 5 , 2)
* t.dist ( 1, 10 , 1) ,  t.dist ( 1, 10 , true) ,  t.dist.2t( 1,10) ,  t.dist.rt ( 1,10) 
*  t.inv ( 0.25 , 10) ,  t.test ( a1:a12 , b1:b12 , 2, 1 ) ,  weibull( 1,3,1,false) 
* z.test ( a1:a12 , 5) , (frequency(a2:a11, b2:b9)}



**MS Excel**
* Formulas , Chart , Dashboard , Statistics , Finance Modeling
* Basics
> * moving around ctrl , shift and arrow keys , toggling relative and absolute reference , editing multiple worksheet
> * Conditional Formatting  - row level , formula , vl , Custom Formatting (error blank cell value duplciate icon sets )
> * sort and filter , fill down , fill right  , paste special , autofilter , group , ungroup 
> * max min countblank , hide and unhide cols and rows , freeze panes , sum max min past 
> * Time saver tricks , SC - range naviagtion , show formula , remove duplicates , grouping , gridlines , horizontal sorting , 
> * find and replace - wildcard ? and * , $ lock cell ref , flash fill , sparklines ,GO TO Spl - data cleaning , ctrl enter , fill blank 
* Formulas
> * Data cleaning : left , right , mid , value , search , substitute , upper lower proper trim len , MS word find and replace digits and letters 
> * Logical - AND OR Not IF AND OR ,IFERROR ,ISnumber is text iserror 
> * Dates - edate , eomonth , text() , text to cols , date cleaning date day month year 
> * Lookup , HLookup , VLookup - is error , col func , match func , w/ true param  , get vl from left side array tbl 
> * VL , VL w TRUE (Slabs) , VL vs IF , VL w MATCH 2d , index and 2 match - rev lookup , SUMIFS criteria - text number date , COUNTIFS 
> * Index and match , Indirect ,  Choose  , Offset - dynamic data list , dependent drown list 
* Advanced
> * pivot tables , Named ranges , Find and replace tips , slicer , dashboard , data validation - drop down , sub total 
> * adv pivot table - grp options( yearly, qtrly,date wise,no slab wise), % option ( % of total/col/row ) ,sum avg count slicer ,100s of report 
> * Data Forms ,  External Data , text to columns , MIS report
> * Split windows - freeze panes , protecting cells , sheets
> * What if analysis  - goal seek , data tables , scenarios , solver addin , scenarios , auditing features
> * Macros - Selection techniques , looping , worksheets , file object 
> * fin modeling - offset choose indirect sumproduct small large round form controls , cell protection
> * locate sample code snippets from google (macros) - index of links , split worksheet , convert nos to words , merge workbooks , extract file name 

**Finance Modelling**
* Cell ref ($) , index() with 2 match , vl with true , indirect w/ cell 
* SC , if and or not iferror , edate eomonth , 
* form buttons , gridlines . grouping , data validation 
* Income stmt , bal sheet cash flow , ratio analysis , 
* debt to service coverage , int coverage , 
* profitability , turnover , terminal value , 
* npv irr , cost of finance , revenue and cost drivers , operating income and costs 
* amortization and depreciation schedule , 
* debt schedules repayment , 
* working capital schedule 
* equity debt drawdown fast modeling std

## xls Links
**books**
* [bks FinModeling](https://corporatefinanceinstitute.com/resources/financial-modeling/best-financial-modeling-books/)

**Concepts**
* Excel Object Model   :   xls Application - Workbook - Worksheet - Range
* [yt xls](https://www.youtube.com/watch?v=9iQj0Lix7UM)
* [Percentage increase and decrease - YouTube](https://www.youtube.com/watch?edufilter=NULL&v=HlX3O9vDzlc)
* [Excel add ins : How to Make your own Excel Add-ins - YouTube](https://www.youtube.com/watch?edufilter=NULL&v=t9MFnBpDHfA)
* [How To Calculate CAGR, IRR & XIRR on Excel Spreadsheet? - YouTube](https://www.youtube.com/watch?edufilter=NULL&v=JD0ootg9JOE)
* [Excel Easy: #1 Excel tutorial on the net](https://www.excel-easy.com/)

**Shortcuts**
* [IMP shortcut keys](https://shortcutworld.com/Shortcuts)
* [xls Shortcuts](https://shortcutworld.com/Excel/win/Microsoft-Excel_Shortcuts)
* [xls short cut2](https://www.myonlinetraininghub.com/excel-shortcuts)

**SME**
* [CAGR Ablebits](https://www.ablebits.com/office-addins-blog/calculate-cagr-excel-formulas/)
* [tax guru xls fx](https://taxguru.in/finance/excel-formulas-shortcuts-bank-reconciliation-emi-calculation-pivot-tables.html)
* [PPT Templates](https://flevy.com/browse/business-document/sales-battlecard-template-78)

**Functions**
* [xls fn](https://www.excelfunctions.net/excel-functions-list.html)
* [xlsJet 350](https://exceljet.net/functions)
* [xls easy fn](https://www.excel-easy.com/functions.html)
* [xls function](https://excelx.com/formulas-functions/)
* [500 Excel Formula Examples | Exceljet](https://exceljet.net/formulas)
* [Excel Formula List - Which formulas you must learn - 100+ examples](https://chandoo.org/wp/excel-formula-list/)
* [Excel Functions List](https://www.excelfunctions.net/excel-functions-list.html)

**Finance Functions**
* [Microsoft Excel Financial Functions - YouTube](https://www.youtube.com/watch?edufilter=NULL&v=-6ERqkxlcFY)
* [Calculate CAGR in Excel: Compound Annual Growth Rate formulas](https://www.ablebits.com/office-addins-blog/2016/08/03/calculate-cagr-excel-formulas/)


**Data Analysis**
* [Group Pivot Table](https://www.excel-easy.com/examples/group-pivot-table-items.html)
* [Create Two-Variable Data Table in Excel (Step by Step Examples)](https://www.wallstreetmojo.com/two-variable-data-table-in-excel/)
* [Percent Application Working with GST PST DISCOUNT TIPS and Reverse Calculations - YouTube](https://www.youtube.com/watch?v=eYlrebch0oU&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=36)
* [Custom Excel number format](https://www.ablebits.com/office-addins-blog/custom-excel-number-format/)



**Tips**
* [Top 100 Excel Tips and TRICKS (Basic + Advanced) (Free PDF)](https://excelchamps.com/blog/tips/)
* [xls tips](https://www.teachexcel.com/excel-tutorial/#9)
* [xls tips300](https://excelchamps.com/guides/tips/)
* [3 ways duplicate](https://spreadsheetplanet.com/duplicate-sheet-in-excel/)
* [download data](https://www.spreadsheetsports.com/free-tools/how-to-download-sport-data-into-a-spreadsheet/)
* [yt text to col](https://www.youtube.com/shorts/sKLEBqSZlTE)
* [Custom Excel number format](https://www.ablebits.com/office-addins-blog/custom-excel-number-format/)
* [Excel select data - YouTube](https://www.youtube.com/watch?v=GBPLRthTsGc&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=15)
* [Excel Autofill - how to quickly enter Months, Days, Dates and Numbers without typing - YouTube](https://www.youtube.com/watch?v=zQOafMG3Iq4&list=PLmMyXRtEtJEY9N3G_nEAobi5b2nusbnPg&index=8)
* [Advanced Find & Replace | Part 1 | Find & Replace - YouTube](https://www.youtube.com/watch?v=ZDuM2oQAiLw&list=PLmMyXRtEtJEY9N3G_nEAobi5b2nusbnPg&index=9)
* [Excel Tutorial - Cleaning Up Data with TRIM, PROPER, and Text to Columns - YouTube](https://www.youtube.com/watch?v=x78JR7XHTro&list=PLmMyXRtEtJEY9N3G_nEAobi5b2nusbnPg&index=10)
* [How to Copy Text from Browser to Excel - YouTube](https://www.youtube.com/watch?v=7UVbaBuUWEA&list=PLmMyXRtEtJEbe9jHvxCL08o6pHnKWJRQ3&index=9)
* [Excel Autofill - how to quickly enter Months, Days, Dates and Numbers without typing - YouTube](https://www.youtube.com/watch?v=zQOafMG3Iq4&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=2)
* [Top 30 Advanced Excel Tips and Tricks - YouTube](https://www.youtube.com/watch?v=Hj4PVFYhqhQ&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=2)
* [Advanced Find & Replace | Part 1 | Find & Replace - YouTube](https://www.youtube.com/watch?v=ZDuM2oQAiLw&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=11)
* [⏱Do in 10sec - Combine Multiple Workbook Into Single Worksheet (NON-MACRO Solution) - YouTube](https://www.youtube.com/watch?v=wIFXqd0m4VY&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=16)
* [Learning Excel: Automatically Download Data from the Web - YouTube](https://www.youtube.com/watch?v=RCcEUpRNsXg&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=21)


**Finance Modeling**
* [How to Build a Financial Model in Excel - Full Tutorial for Beginners - YouTube](https://www.youtube.com/watch?edufilter=NULL&v=-ivpFNCU4CY)
* [How to Build a Basic Financial Model in Excel - YouTube](https://www.youtube.com/watch?edufilter=NULL&v=Wws6T9uPVfA)
* [Financial Modeling Tutorials - Quantitative Portfolio Management | Quant 101 - YouTube](https://www.youtube.com/playlist?list=PL6YwPExkSESoghM_-FoS0VVI7elc4dLVB)
* [Financial Modeling - CMU - Compton 2-2-18.pdf](https://www.cmu.edu/swartz-center-for-entrepreneurship/assets/connects-spring-2018/Financial%20Modeling%20-%20CMU%20-%20Compton%202-2-18.pdf)
* [Financial Modelling Best Practices - YouTube](https://www.youtube.com/watch?v=lvVfN6uFrrM&list=PLmMyXRtEtJEY9N3G_nEAobi5b2nusbnPg&index=15)
* [Financial Modeling Skills - The Top 10 Skills You Must Have!](https://corporatefinanceinstitute.com/resources/knowledge/modeling/financial-modeling-skills/)
* [Top 5 Excel Features for Financial Modellers - YouTube](https://www.youtube.com/watch?v=HGlYRbxpVJU&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=12)
* [Core Financial Modeling Part 1 - YouTube](https://www.youtube.com/watch?v=BXP0i1TIvrg&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=13)
* [Advanced Financial Modeling In Excel - Essentials of Excel Skills in Building a Financial Model - YouTube](https://www.youtube.com/watch?v=IW8Jp4-8q-Y&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=22)
* [The great Excel-based project plan template explained - tacticalprojectmanager.com - YouTube](https://www.youtube.com/watch?v=gyySngGuWqQ&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=32)




**vba**
* [EAF #37 - Excel VBA Loop to Find Records Matching Search Criteria - YouTube](https://www.youtube.com/watch?v=QOxhRSCfHaw&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=3)
* [Excel for Investment Banking: VBA and How to Use It - YouTube](https://www.youtube.com/watch?v=VpY-v9Gn6YA&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=23)
* [18 ready-to-use VBA Codes that will save your day](https://yonkov.github.io/post/18-ready-to-use-vba-codes-that-will-save-your-day/)


**Statistics**
* [xls Stats fn](https://real-statistics.com/excel-capabilities/built-in-statistical-functions/)
* [xls Stats fn2](https://bettersolutions.com/excel/functions/statistical-category.htm) 
* [wsj 2 Var Data ](https://www.wallstreetmojo.com/two-variable-data-table-in-excel/)
* [Scatter plot](https://www.excel-easy.com/examples/scatter-plot.html)
* [Create a Basic Control Chart - YouTube](https://www.youtube.com/watch?v=os17KYZAnd0)
* [Create Control Charts (X-Bar & R Chart) in Excel - YouTube](https://www.youtube.com/watch?v=krowVMzxecI)
* [Interpretation of control charts SPC 7QC Tool - YouTube](https://www.youtube.com/watch?v=jBO-W8cKqLw)
* [How To Make Normal Distribution Graph in Excel? (With Examples)](https://www.educba.com/normal-distribution-graph-in-excel/?source=leftnav)
* [Scatter Chart in Excel (Examples) | How To Create Scatter Chart in Excel?](https://www.educba.com/scatter-chart-in-excel/?source=leftnav)
* [Statistics 101: Population vs Sample Data - YouTube](https://www.youtube.com/watch?v=8X2xfwBP4uo&list=PLmMyXRtEtJEZ4Mt2eOzcARIIqjF4DrwEO&index=1)
* [The Five Number Summary, Boxplots, and Outliers (1.6) - YouTube](https://www.youtube.com/watch?v=tpToLyZibKM&list=PLmMyXRtEtJEZ4Mt2eOzcARIIqjF4DrwEO&index=5)
* [What is RStudio and Why Should You Download It? | R Tutorial 1.1 | MarinStatsLectures - YouTube](https://www.youtube.com/watch?v=riONFzJdXcs&list=PLmMyXRtEtJEZ4Mt2eOzcARIIqjF4DrwEO&index=7)
* [Bell Curve in Excel | How To Make Bell Curve in Excel?](https://www.educba.com/bell-curve-in-excel/?source=leftnav)
* [Bubble Chart in Excel (Examples) | How to Create Bubble Chart?](https://www.educba.com/bubble-chart-in-excel/)
* [Control Charts in Excel | How to Create Control Charts in Excel?](https://www.educba.com/control-charts-in-excel/)
* [Understanding the normal distribution - statistics help - YouTube](https://www.youtube.com/watch?v=mtH1fmUVkfE&list=PLmMyXRtEtJEZ4Mt2eOzcARIIqjF4DrwEO&index=9)
* [Interpretation of control charts SPC 7QC Tool - YouTube](https://www.youtube.com/watch?v=jBO-W8cKqLw)


**Others**
* [The Importance of Having a Business Playbook - Sterling Woods Group](https://sterlingwoods.com/blog/business-playbook/)
* [meckko graphics](https://www.mekkographics.com/wp-content/uploads/2013/10/Examples-of-Strategy-Consulting-Firm-Client-Presentations.pdf)
* [economist chart of day](https://www.economist.com/graphic-detail)
* [Cold calling scripts](https://www.pipedrive.com/en/blog/cold-calling-scripts)
* [How to create multiple folder at once Using Excel and Batch file - YouTube](https://www.youtube.com/watch?v=ujvrWhDH7FM&list=PLmMyXRtEtJEaqQeA_068ga5GVikqkGAR9&index=3)
* [Export highlighted text from pdf using free pdf Exchange Viewer - YouTube](https://www.youtube.com/watch?v=r46uaho58DM&list=PLmMyXRtEtJEaqQeA_068ga5GVikqkGAR9&index=22)




## MS PowerPoint

**SME**
* [PPT Templates](https://flevy.com/browse/business-document/sales-battlecard-template-78)
* [Basic Consultant Diagrams - The Art of Gig](https://artofgig.substack.com/p/basic-consultant-diagrams)
* [Sample Project Plan using MS Project | Project Management Templates](https://www.techno-pm.com/p/sample-it-project-plan.html)

**concepts**
* [Free PowerPoint Tutorial at GCFGlobal](https://edu.gcfglobal.org/en/powerpoint/)

## MS PPT
**MS Powerpoint** 
* Quick Access Toolbar , Guides , Gridlines and Rulers , Views - Normal , Sorter , outline , notes , slide show 
* Formatting - Slides , Text , background , para alignment , line spacing , bullets and numbering , format placeholder
* Align Middle Top Bottom , Distribute Horizontally Vertically
* Control M = New Slide , Right Click Layout(pictures , title slide , tables , chart), Photos Layout resize
* Custom Design Templates - slide masters title master , logo , custom bullet points
* Create Shapes - Hold Shift Key ,  Copy with Ctrl Drag , Duplicate Ctrl Shift Drag , Resize Shift and Drag ,St Line - Hold Shift Key and drag
* Shapes : Cropping to Shape , Edit Shape Points , Break the Picture into Shapes 
* Ctrl G Simple Grouping  , Ctrl Shift G Ungroup , Drawing objects , scale and rotate objects autoshapes 
* Smart art diagrams , Format painter , Eyedropper - Color Picker
* Consultant deck : Minto Pyramid Principle  , SCQA (Situation , Complication , Question , Answer) , Mckinsey Deck , BCG Deck , Pitch Book
* [Flow chart from MS](https://support.office.com/en-us/article/Create-a-flow-chart-af4e3f4c-3854-486a-88ff-eb35692663dc)
* Blank Slide for PPT : hold  [Shift] key and click  Insert New Slide icon on your toolbar.
* [ppt adv](https://www.youtube.com/watch?v=BSildZzHn2Y&list=PLmMyXRtEtJEaMk5au5y8p8avI5kJuQPHS&index=4&pp=gAQBiAQB)
* [read web pages](https://www.youtube.com/watch?v=Iln9oG8Rsig&list=WL&index=5&pp=gAQBiAQB)
* [g slide](https://www.youtube.com/watch?v=b_CsDAhdtpo&list=WL&index=6&pp=gAQBiAQB)
* [print pinterest board](https://www.youtube.com/watch?v=o-SspDWtwuU&list=WL&index=7&pp=gAQBiAQB)

**basics**
* [yt gcf ppt](https://www.youtube.com/playlist?list=PLpQQipWcxwt_KvhjMTsADzon_GY_vBGRL)
* [yt ibank](https://www.youtube.com/playlist?list=PLD14Rz0JtYhhJfYbUAjE2IbX5Wc6F1HUD)

**tips**
* [yt ppt 30tips](https://www.youtube.com/watch?v=0GW4vT7d3nc&pp=ygUacG93ZXJwb2ludCB0aXBzIGFuZCB0cmlja3M%3D)
* [yt 8 tips](https://www.youtube.com/watch?v=-Ab-HYN0WUo&pp=ygUacG93ZXJwb2ludCB0aXBzIGFuZCB0cmlja3M%3D)

**Tips**
* [Advanced PowerPoint Skills Demo - YouTube](https://www.youtube.com/watch?v=BSildZzHn2Y&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=9)
* [How to Convert Text to Shapes in PowerPoint - YouTube](https://www.youtube.com/watch?v=MRN_FFIDDIo&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=20)
* [14 Basic PowerPoint Hacks From a Former Strategy Consultant - YouTube](https://www.youtube.com/watch?v=LC_xsbIHg-4&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=17)
* [Secret PowerPoint Shortcut (With Alt Keys) - YouTube](https://www.youtube.com/watch?v=UA_J4W8YKKo&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=27)
* [Design an awesome "Our Clients" slide in PowerPoint - YouTube](https://www.youtube.com/watch?v=pket6Xkabc0&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=30)
* [Webinar: Time-Saving PowerPoint Hacks You Need to Know - YouTube](https://www.youtube.com/watch?v=SvHv2euLP6c&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=33)
* [PowerPoint 2007: Relationship Diagram - YouTube](https://www.youtube.com/watch?v=I7HWqDY6jGo&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=34)
* [14 Basic PowerPoint Hacks From a Former Strategy Consultant - YouTube](https://www.youtube.com/watch?v=LC_xsbIHg-4&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=3)
* [10 BEST PRACTICES for Investment Banking Analysts | Investment Banking Excel Shortcuts - YouTube](https://www.youtube.com/watch?v=YHu3nZgaAnE&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=4)
* [PowerPoint Shortcuts Investment Banking: Quick Tips - YouTube](https://www.youtube.com/watch?v=tnJ1e2xJmFc&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=5)
* [Excel, PowerPoint and Presentations for Investment Bankers - YouTube](https://www.youtube.com/watch?v=_4OaKBYkjis&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=6)
* [Presenting Financials with PowerPoint - YouTube](https://www.youtube.com/watch?v=BSENIYnjlTA&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=6)
* [Company Profile in PowerPoint: Alignment Tricks - YouTube](https://www.youtube.com/watch?v=wWdwicGLWGE&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=7)
* [Top 50 PowerPoint Shortcuts for Consultants - YouTube](https://www.youtube.com/watch?v=pv6kNBYEivc&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=8)
* [PowerPoint Shortcuts for Investment Bankers Introduction - YouTube](https://www.youtube.com/watch?v=FFylnG_L_Jk&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=9)
* [PowerPoint Quick Tip: Customize The Quick Access Toolbar - YouTube](https://www.youtube.com/watch?v=SAK61Jru0Ks&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=10)
* [PowerPoint: Aligning, Ordering, and Grouping Objects - YouTube](https://www.youtube.com/watch?v=2GyjYgr-tSM&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=11)
* [PowerPoint: Slide Master View - YouTube](https://www.youtube.com/watch?v=h6ARCTypPTg&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=12)
* [PowerPoint: Inserting Pictures - YouTube](https://www.youtube.com/watch?v=I-xlLwC4ERc&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=13)
* [PowerPoint: Text Basics - YouTube](https://www.youtube.com/watch?v=F9RL0Lk5cmw&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=14)
* [PowerPoint: Tables - YouTube](https://www.youtube.com/watch?v=LX8cxAHvnlg&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=15)
* [How to do a rotating Flip Over Effect in PowerPoint - YouTube](https://www.youtube.com/watch?v=GQuiRAtFpPc&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=16)
* [PowerPoint: SmartArt Graphics - YouTube](https://www.youtube.com/watch?v=V0xyOk6DC8c&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=17)
* [SmartArt Animation : PowerPoint Smartart Series #16 - YouTube](https://www.youtube.com/watch?v=NLO07m9bfQs&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=18)
* [Convert Your Text Bullet Points to SmartArt fast and easy! - YouTube](https://www.youtube.com/watch?v=7yJ-6_Ns5vs&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=18)
* [PowerPoint: Convert Bullets to SmartArt in PowerPoint | Microsoft Office Training Orlando - YouTube](https://www.youtube.com/watch?v=9wvp9TLz-1k&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=19)
* [PowerPoint - covert bullets to SmartArt by Chris Menard - YouTube](https://www.youtube.com/watch?v=MnMeJU6YGiE&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=20)
* [Duplicating and Positioning Shapes in PowerPoint - YouTube](https://www.youtube.com/watch?v=3qvO8yuoYMM&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=21)
* [Duplicating objects in PowerPoint - YouTube](https://www.youtube.com/watch?v=HChtNrXK-Ls&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=22)
* [Animated PowerPoint Graphic using SmartArt - YouTube](https://www.youtube.com/watch?v=EPLL-ohsRvg&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=23)
* [How to Resize Tables, Rows and Columns in Power Point - Office 365 - YouTube](https://www.youtube.com/watch?v=0RBmJp-WBf0&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=24)
* [Power Point 2010 | Change slide size From 4:3 to 16:9 | Microsoft office 2010 - YouTube](https://www.youtube.com/watch?v=-B1JY_C5xAA&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=25)
* [How to Make Your Powerpoint Tables Look Sexy - YouTube](https://www.youtube.com/watch?v=vWSh0QqAqao&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=26)
* [How to make a creative Table format in PowerPoint | Table Layout | Table Styles - YouTube](https://www.youtube.com/watch?v=LHX9c5sKrKQ&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=27)
* [How to Use New Windows,Arrange All,Cascade,Move Split,Switch Windows - YouTube](https://www.youtube.com/watch?v=9h-P7SahsuU&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=28)
* [How to customize the view in PowerPoint - YouTube](https://www.youtube.com/watch?v=2ieM-bui75I&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=29)
* [Move, Rotate, and Control Ruler in Microsoft PPT and How to Draw Parallel Lines in Microsoft PPT - YouTube](https://www.youtube.com/watch?v=9om3mqToDZ8&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=30)
* [T.Ppt - YouTube](https://www.youtube.com/playlist?list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC)
* [Aligning and Distrubuting Shapes in PowerPoint - Top Tips - YouTube](https://www.youtube.com/watch?v=ynHbEP7O3y4&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=2)
* [How to Create Organizational Chart in PowerPoint | Step-by-Step Tutorial - YouTube](https://www.youtube.com/watch?v=SDKyDPl-r6g&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=3)
* [How to make a timeline in powerpoint - YouTube](https://www.youtube.com/watch?v=fMC-Bn86Q4w&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=4)
* [Avoid these 5 mistakes while making PPT slides - YouTube](https://www.youtube.com/watch?v=pL3Hbom6oPk&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=5)
* [HOW TO MAKE ATTRACTIVE POWERPOINT PRESENTATION | Case Competitions PPT MBA Summer Internship PPT - YouTube](https://www.youtube.com/watch?v=8xTkHA8dHhg&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=6)
* [How to use Eyedropper Tool in PowerPoint - YouTube](https://www.youtube.com/watch?v=N1alsSRGr58&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=7)
* [What is an eye dropper in MS Power point | how eye dropper works | PART 04 - YouTube](https://www.youtube.com/watch?v=AddSzsgo51Q&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=8)
* [How to Align Objects Quickly in PowerPoint - YouTube](https://www.youtube.com/watch?v=yvozrEOTC4Q&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=9)
* [PPoint 14 - How to Use Rulers, Guides and Gridlines - YouTube](https://www.youtube.com/watch?v=vfmooaiM9uI&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=10)
* [Quick Access Toolbar Advanced PowerPoint Tutorial - YouTube](https://www.youtube.com/watch?v=AJzZYp0B0ps&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=11)
* [Shapes vs. Text Boxes vs. Placeholders (Microsoft PowerPoint) - YouTube](https://www.youtube.com/watch?v=09Fl6P-vQIw&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=12)
* [Resizing and Rescaling Objects in PowerPoint - YouTube](https://www.youtube.com/watch?v=61_oP807kNE&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=13)
* [PowerPoint 2016/365 - Turn on the Ruler, Grid and Guides - YouTube](https://www.youtube.com/watch?v=OmtyxY9FOEA&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=14)
* [How to Align and Rotate Shapes/Objects in a Slide in Power Point - Office 365 - YouTube](https://www.youtube.com/watch?v=xlHfZ6TAE5k&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=15)
* [How to use PowerPoint Layers - YouTube](https://www.youtube.com/watch?v=TSNuB_fdVMs&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=16)
* [Managing Objects on Layers in PowerPoint - Everything You Need to Know - YouTube](https://www.youtube.com/watch?v=sX2R93TIpUI&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=16)
* [How to layer objects on slides in Microsoft PowerPoint - YouTube](https://www.youtube.com/watch?v=jrwjdiRNsHo&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=18)
* [How to Layer Objects in PowerPoint | Easy Graphic Design in PowerPoint - YouTube](https://www.youtube.com/watch?v=ge9FWMQZlLU&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=19)
* [1.Microsoft PowerPoint Basics| Beginners Guide to PowerPoint | Merge Shape Options | Combine Shapes - YouTube](https://www.youtube.com/watch?v=-5pUNZIhZlE&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=20)
* [Everything About How to Use Gradients in Presentations Explained | Microsoft Office PowerPoint Class - YouTube](https://www.youtube.com/watch?v=MjbgUrd2O7Q&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=21)
* [How to design a gradient slide in powerpoint ✔ - YouTube](https://www.youtube.com/watch?v=1KKTCKBDDGE&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=22)
* [25 PowerPoint 2019 Tips and Tricks In 20 Minutes - YouTube](https://www.youtube.com/watch?v=ux_fBooO33U&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=22)
* [4 PowerPoint Tricks You Don't Know - YouTube](https://www.youtube.com/watch?v=05OW0Ce8rT8&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=23)
* [Microsoft PowerPoint: Top 25 Keyboard Shortcuts - YouTube](https://www.youtube.com/watch?v=JuK8yR3Whjw&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=24)
* [Advanced Object Alignment in PowerPoint ✔ - YouTube](https://www.youtube.com/watch?v=s93Wen0_imo&list=PLmMyXRtEtJEbAOUmcI4oSwy9OEKcaH7GC&index=26)
* [Poster med SmartArt i PowerPoint - YouTube](https://www.youtube.com/watch?v=qBmKbJE0ycQ&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=37)
* [PPT Design Tip: Paste Special in PowerPoint - YouTube](https://www.youtube.com/watch?v=EGc-g8xjgeo&list=PLmMyXRtEtJEYEbVO5Freg35Xl6HzMm63z&index=38)
* [PowerPoint Tutorial | Chapter 1: Design Essentials - YouTube](https://www.youtube.com/watch?v=sGwpsq4tFIo&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=14)
* [- YouTube](https://www.youtube.com/watch?v=G-7BqyKvBy4&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=19)
* [Creative Ideas to Present Tables in Business Presentation (PowerPoint Tips) - YouTube](https://www.youtube.com/watch?v=uXvd95q3sKw&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=21)
* [Human Resource Consulting PowerPoint Presentation Slides - YouTube](https://www.youtube.com/watch?v=lGV7bV1QHEA&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=22)
* [HOW TO WRITE ACTION TITLES - Action Titles for PowerPoint management presentations (consulting) - YouTube](https://www.youtube.com/watch?v=rSk11YqnXoc&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=23)

## Yt Consultant Deck
**yt SME playlist**
* [yt smartart](https://www.youtube.com/playlist?list=PLtcVLF1AuAwCC1VrXptiKpwgNaIYvtPF-)
* [yt pl FirmLearning](https://www.youtube.com/@FirmLearning/playlists)
* [yt pl DanGaletta](https://www.youtube.com/@DanGalletta/playlists)
* [yt pl Analyst Academy](https://www.youtube.com/@AnalystAcademy/playlists)
* [yt pl Strategy U](https://www.youtube.com/@StrategyU/playlists)

**Mckinsey Deck**
* [Mck deck](https://www.consultantsmind.com/2016/02/28/mckinsey-presentation/)
* [30 mck Deck](https://www.consultantsmind.com/2017/04/23/30-mckinsey-presentations/)
* [yt deck storytelling](https://youtu.be/CY1Y367KEko?si=ATX7NiDTYEIykFpQ)
* [Flash Report #2 - YouTube](https://www.youtube.com/watch?v=30Otkai_QB4&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=3)
* [How To Use Visual Notes To Prepare For An Interview - YouTube](https://www.youtube.com/watch?v=yHHm59NplJM&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=4)
* [Management Consulting Presentation – examples of slides from consulting projects - YouTube](https://www.youtube.com/watch?v=HbvWY2-Oi7E&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=5)
* [Why Consultants Use the Pyramid Principle - YouTube](https://www.youtube.com/watch?v=dqGD5iqEfRY&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=6)
* [Business Consulting PPT Templates - YouTube](https://www.youtube.com/watch?v=-ppwOsyT6W0&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=7)
* [Powerpoint consulting templates, diagrams and maps - YouTube](https://www.youtube.com/watch?v=d5V22EO76W0&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=7)
* [PowerPoint for Consultants Part 1 | Preview - YouTube](https://www.youtube.com/watch?v=gUKtoIYv-60&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=8)
* [PowerPoint for consultants Part 2 | Preview - YouTube](https://www.youtube.com/watch?v=TCqzxBmJies&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=9)
* [How to sketch a Management Consulting Presentation - YouTube](https://www.youtube.com/watch?v=6ihc7PPm9I8&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=10)
* [Ultimate Strategy Consulting Slide Pack - YouTube](https://www.youtube.com/watch?v=YvMzag7E_X8&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=11)
* [- YouTube](https://www.youtube.com/watch?v=Nhh_MuJWHz8&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=12)
* [- YouTube](https://www.youtube.com/watch?v=PJkBmgnSNdw&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=13)
* [Top 50 PowerPoint Shortcuts for Consultants - YouTube](https://www.youtube.com/watch?v=pv6kNBYEivc&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=18)
* [Why consulting firms use PowerPoint - YouTube](https://www.youtube.com/watch?v=93wTIfUcrPg&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=20)
* [SLIDE BLUEPRINTS FOR MANAGEMENT PRESENTATIONS - From Ex-McKinsey strategy consultant - YouTube](https://www.youtube.com/watch?v=B2t2a7IzJMU&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=25)
* [Management Consulting Storyboard. How, When and Why | Strategic Management - YouTube](https://www.youtube.com/watch?v=u6mOgliFGsc&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=29)
* [Top 8 PowerPoint Hacks for Consultants - YouTube](https://www.youtube.com/watch?v=-Ab-HYN0WUo&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=30)
* [10 REAL Consulting Presentations from McKinsey, BCG, Bain and more (and where to download them) - YouTube](https://www.youtube.com/watch?v=LCM9Pes2jD4&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=31)
* [Consulting Principles - Part 6 - Pyramid Principle! - YouTube](https://www.youtube.com/watch?v=QqmfvGrsCNg&list=PLmMyXRtEtJEZzUTCRxK__1QNNbOkzysr_&index=32)
