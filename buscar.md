package buscar;

import javax.swing.JOptionPane;


public class Buscar {

   
    public static void main(String[] args) {
        int Accion=10;
        cola num = new cola();
        // diseÃ±o del programa, con la clase JoptionPane, la cual 
       // nos permitira mostrar la ventana de inicio de la aplicacion, en paltalla.
        while (Accion!=0) {            
            Accion=Integer.parseInt(JOptionPane.showInputDialog(null, "Seleccione la accion a realizar"

                + "\n 3. Mostrar Cima"
                + "\n 4. Imprime Cola"
               
                + "\n 0. Salir"));
        //usamos la sentencia de condicional switch, aunque tambien se podia trabjar con if.
        switch(Accion)
        
            case 3:
                num.Cima();
                break;
        
        
    
    

