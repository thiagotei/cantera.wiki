Welcome to the cantera wiki!

## Compiling with Rose ## 

There is a [Cantera branch](https://github.com/thiagotei/cantera/tree/addRoseCompv221) that applied all the following steps.  
The [roseCompiler](https://github.com/thiagotei/rose) used is based on my own fork.
In order to compile cantera with Rose I had to:

  * Modify SConstruct:
     * Add flag that is the same for fortran:
     ```
     elif 'roseCompiler' in env['FORTRAN']:
         env['FORTRANMODDIRPREFIX'] = '-J'
     ```
  * Change one interface method, once OFP does not accept the use of Fortran keywords as names. 
In file `src/fortran/cantera.f90` I had to change `write` to `writeA`:
   ```fortran
   INTERFACE writeA
      MODULE PROCEDURE ctxml_write
   END INTERFACE writeA
   ```
  * [Not fixed] Rose is generating a wrong command line. [Issue filed here](https://github.com/thiagotei/rose/issues/3).
    
     