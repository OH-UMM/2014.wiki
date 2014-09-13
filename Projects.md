### Here are the projects for the Open Source workshop at UMM, Saturday Sept 13th:

### [FreeDOS Wiki](http://www.freedos.org/wiki/) cleanup
   * Language: no specific language required. 
   * Mentor: Jim Hall
   * Description: The FreeDOS website has a bunch of Technical Notes that were originally saved from emails directly into text files. I prefer to move these into the FreeDOS Wiki where they can be more useful. The Technical Notes will need to be wiki-ized (i.e. editing, so they are short articles instead of long emails). There are 327 Technical Notes, but not all of them will make it into the FreeDOS Wiki. For each Technical Note, we'll need to read through the note, see if there's a topic about it already in the wiki - if not, we might create one based on the Technical Note. 
   * See [http://www.freedos.org/wiki/index.php/Technotes](http://www.freedos.org/wiki/index.php/Technotes)

### FreeDOS News page
   * Language: PHP
   * Mentor: Jim Hall
   * Description: moving off the old code, and promoting the new News code as the basis of the front page news feed. This will require some refactoring of the existing News code, since it's a little kludgy. It's not very big code (it just displays a news feed, using MagpieRSS as the RSS aggregator) and should be do-able within an hour. The FreeDOS News page should display a feed of all news items from the SourceForge project news RSS, at [http://sourceforge.net/p/freedos/news/feed](http://sourceforge.net/p/freedos/news/feed). The SourceForge RSS links back to items in the SourceForge news system (no surprise there) but I prefer to have the FreeDOS News page link back to items on the FreeDOS News page. For example, rather than having a FreeDOS News item link to [http://sourceforge.net/p/freedos/news/2014/09/carbonos-based-on-freedos](http://sourceforge.net/p/freedos/news/2014/09/carbonos-based-on-freedos) it should link to something like [http://www.freedos.org/news/?item=2014/09/carbonos-based-on-freedos](http://www.freedos.org/news/?item=2014/09/carbonos-based-on-freedos)
I wrote code to munge the SourceForge RSS to do this [http://www.freedos.org/news/rss.php](http://www.freedos.org/news/rss.php) but it was a quick effort, and I never went back to completely update the FreeDOS News page to use the new code. I'm still using a kludge mix of old and new code, so FreeDOS News items aren't actually linking back to the FreeDOS News page.
   * See [http://www.freedos.org/wiki/index.php/Newsitems](http://www.freedos.org/wiki/index.php/Newsitems)

### [http://sourceforge.net/projects/senetgame/](Senetgame) (GNU GPL).
   * Language: Java (but item 4 is a possible artistic contribution; no language required)
   * Mentor: Elena Machkasova (suggested by Jim Hall)
   * Description: some known bugs/enhancements include: 

`1. Fix the build so that the game runs via Java ("java -jar ..") rather than relying on the compiled  Senet.exe Windows binary.`

`2. Remove the dependency to do an exec() to switch between menu (Senet.jar) and game (Senet.exe). Here are the instances (3 files):`

`$ find source/ -type f -exec fgrep Runtime.getRuntime {} \; -print`
        `Process p = Runtime.getRuntime().exec("Senet.exe");`

`source/menu src/MenuFrame.java`
        `Process p = Runtime.getRuntime().exec("java -jar Senet.jar");`

`source/Senet.pde`
        `Process p = Runtime.getRuntime().exec("java -jar Senet.jar");`
`source/Senet.java`


`3. Update the program to use completely Free audio files, rather than MP3 and WAV (neither is completely Free - see wikipedia). This would require finding new audio files to replace the MP3 and WAV files, perhaps in AU or OGG. Here are the instances of PlaySound (1 file):`

`$ fgrep -i playsound *java */*java`

`Senet.java:    standard.PlaySound("data\\sound\\Touching Moments.mp3");`

`Senet.java:    standard.PlaySound("data\\sound\\Alchemists Tower.mp3");`

`Senet.java:  public void PlaySound(String s)`

`Senet.java:    standard.PlaySound("data\\sound\\throwSound.wav");`

`Senet.java:        standard.PlaySound("data\\sound\\illegalTurn.wav");`

`Senet.java:    standard.PlaySound("data\\sound\\swapSound.wav");`

`4. Update the images.  The game only uses PNG images; here are the instances (2 files):`
`$ fgrep -i png *java */*java`

`Senet.java:  javax.swing.ImageIcon titlebaricon = new javax.swing.ImageIcon(loadBytes("data\\img\\ankhIcon.png"));`

`Senet.java:    standard.GetWinner("lightwins.png");`

`Senet.java:    standard.GetWinner("darkwins.png");`

`Senet.java:    DrawImage("data\\img\\ankh.png",5 * rectWidth,rectHeight * 1);`

`Senet.java:    DrawImage("data\\img\\vulture.png",5 * rectWidth,rectHeight * 2);`

`Senet.java:    DrawImage("data\\img\\water.png",6 * rectWidth,rectHeight * 2);`

`Senet.java:    DrawImage("data\\img\\stones.png",7 * rectWidth,rectHeight * 2);`

`Senet.java:    DrawImage("data\\img\\eye.png",8 * rectWidth,rectHeight * 2);`

`menu src/MenuFrame.java:        setIconImage(new javax.swing.ImageIcon(getClass().getResource("/ankhIcon.png")).getImage());`

`menu src/MenuFrame.java:        jLabel1.setIcon(new javax.swing.ImageIcon(getClass().getResource("/hiero1.png"))); // NOI18N`

`menu src/MenuFrame.java:        jLabel2.setIcon(new javax.swing.ImageIcon(getClass().getResource("/hiero2.png"))); // NOI18N`

`menu src/MenuFrame.java:        jLabel3.setIcon(new javax.swing.ImageIcon(getClass().getResource("/title.PNG"))); // NOI18N`

`menu src/MenuFrame.java:        aboutLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/aboutImage.PNG"))); // NOI18N`
`​`

`​5. Add different themes. This builds on #4. It would be cool to add a variable into the path to the graphics images. Instead of "data/img/ankhIcon.png" use something like "data/themes/default/ankhIcon.png" and "data/themes/modern/ankhIcon.png" and "data/themes/neon/ankhIcon.png". For a quick fix, the theme could be hardcoded, or set as an environment variable. As a longer-term project (something a student might do outside of this event) would create an Options menu to set the theme.`

`6. Add achievements. Some simple achievements might be "win as black," "win as white," "win before opponent moves any pieces off board," "win without falling in the water," etc. A longer-term project (outside of this event) would create a menu to view the available achievements, and mark the ones you've already earned.`

### AngularJS directive
   * Language: Javascript 
   * Mentors: Noah Keitel, Bejamin Kitt, KK Lamberty, Joe Einertson 
   * Description: Currently developers who can work with the MEAN stack (Mongo, Express, Angular, Node) are in high demand and low supply. We were thinking we could give student’s a glimpse of AngularJS by working with or creating an open source [directive](https://docs.angularjs.org/guide/directive). This would provide an encapsulated project which could be finished in a day, while also providing the students an opportunity to have their work get used in other Angular projects.

### Ideas for python projects 
   * Language: python
   * Mentors: Joe Beaver
   * Contribute to OpenHatch source or work on any python-based open source games, such as [ http://www.pygame.org/project-Squirrel+Eat+Squirrel-1853-.html]( http://www.pygame.org/project-Squirrel+Eat+Squirrel-1853-.html)


### Looking for more projects? Not sure where to start? Here are some more resources:

[Finding A Project](https://openhatch.org/wiki/Open_Source_Comes_to_Campus/Curriculum/Finding_a_Project)

Here are some tasks well suited to newcomers:
* [Testing Setup Instructions](http://openhatch.github.io/open-source-comes-to-campus/lessons/newcomer-tasks/setup/#/) 
* [Improving Accessibility](http://openhatch.github.io/open-source-comes-to-campus/lessons/newcomer-tasks/accessibility/#/) 
* [Issue Tracker Cleaning](https://openhatch.org/w/index.php?title=Open_Source_Comes_to_Campus/Newcomer_Tasks/Issue_Tracker_Cleaning)