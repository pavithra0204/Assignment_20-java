import java.io.*;
import java.util.*;

class movie_script
{

  private String movie_name;
  private String hero_name;
  private String director;
  private String dialogue;

   public void actmovie()
    {
       System.out.println("enter the movie name, hero name , director, dialogue");
       Scanner sc = new Scanner(System.in);

       movie_name=sc.nextLine();
       hero_name=sc.nextLine();
       director=sc.nextLine();
       dialogue=sc.nextLine();
    }
   public void printname()
    {
        System.out.println("movie_name:" +movie_name);
        System.out.println("hero_name:" +hero_name);
        System.out.println("director:" +director);
        System.out.println("dialogue:" +dialogue);
    }
}
class movie_template
{
   public static void main(String []args)
    {
       movie_script m1 = new movie_script();
       movie_script m2 = new movie_script();

       m1.actmovie();
       m2.actmovie();

       m1.printname();
       m2.printname();
    }
}

output :
enter the movie name, hero name , director, dialogue
varanam ayiram
suriya
goutham
believe
enter the movie name, hero name , director, dialogue
aanjaan
surya
lingu
confidence
movie_name:varanam ayiram
hero_name:suriya
director:goutham
dialogue:believe
movie_name:aanjaan
hero_name:surya
director:lingu
dialogue:confidence









