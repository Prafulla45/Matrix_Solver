Steps to use graphics library:

   (i)     The compiler doesn't recognize graphics library at first  so open cjason and proive "include" path 

        ---> After Opening New terminal following command are given <---

    (ii) "C:\\Users\\Prafulla\\Documents\\SFML_Necessities\\Compressed\\SFML-2.6.0\\include"

  (iii)  g++ -c main.cpp -I"C:\Users\Prafulla\Documents\SFML_Necessities\Compressed\SFML-2.6.0\include" -DSFML_STATIC -I"D:\toolbox       \eigen-3.4.0" 

  (iv)  g++ matrix.o -o matrix -L"C:\Users\Prafulla\Documents\SFML_Necessities\Compressed\SFML-2.6.0\lib" -lsfml-graphics -lsfml-window -lsfml-system

                      ---> Now copy all the dll file from bin to the folder which contain the executable file as well...


      ( Note : You need to have sfml preinstalled in the pc and downloaded eigen library )                       
