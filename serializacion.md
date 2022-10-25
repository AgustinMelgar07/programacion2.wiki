
import java.io.FileWriter;

class Main {

    public static void main(String[]args){

        Escritura escribeElArchivo = new Escritura();
        escribeElArchivo.escribir();

    }

}

class Escritura{

    public void escribir(){

        String texto = "kksdlosdpmsdmkdd";

        try {

            FileWriter escriturua = new FileWriter("C:\\Users\\Usuario\\Downloads\\zzz.txt", true);

            for(int i =0; i < texto.length(); i++){
                escriturua.write(texto.charAt(i));
            }
            escriturua.write("\n");
            escriturua.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

}
-------------------------------
import java.io.Serializable;

//debemos mplementar la interface serializable
public class Personas implements Serializable{

    private String nombre;
    private int dni;

    public Personas(String nombre, int dni) {
        this.nombre = nombre;
        this.dni = dni;
    }

    public String toString() {
        return this.nombre+" ("+this.dni+")";
    }

}