## Making Enchilada
![Enchilada](https://raw.githubusercontent.com/enbock/Time-Tracker/develop/doc/assets/UncleBobMartinEnchilada.png)

Robert C. Martin, the author of the Clean Code and Clean Architecture books, gave a the principle to do TDD(in a practical way). For it have made over the years many presentations like:
* https://www.youtube.com/watch?v=o_TH-Y78tt4
* https://www.youtube.com/watch?v=HhNIttd87xs

In the 2nd video a saw the first time that pattern and smiled alot about "[Enchilada](https://youtu.be/HhNIttd87xs?t=3927)". Since that is all cool architected stuff "Enchilada" for me.

### The first steps
Ok, so how we can use it now in that small experimental project?    
At last time I introduced the dependency injection, which made the responsibility more clear. Especially for the Themes and Language Manager.      
At this point I what to start with some *Interactors*. Of course the cases are really small:
* Change Themes
* Change Language

What is business wise to do?
1. Is theme/language already selected, when do nothing.
1. Tell the manager the new choice.
1. Inform view (this will put temporally here)

For the first steps, we want ignore the *View Model* and the *Presenter*. Also instead of *Entity Gateway* I'll use the Manager directly. We come later back to that points.

What I want to archive?     
Each work need a goal. We will not just "do like R. C. Martin says". We want to understand. So the target this time, will be, that the interaction between _Managers_ and "_Controller_"(still the View isolation stay missing) will be cutted by the interactor.      
That allow an more easy change on the managers without coupled to the controlling area, like currently.