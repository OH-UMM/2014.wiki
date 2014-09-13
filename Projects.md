### Here are the projects for the Open Source workshop at UMM, Saturday Sept 13th:

1. FreeDOS Wiki cleanup
   * Language: no specific language required. 
   * Mentor: Jim Hall
   * Description: TBA

2. FreeDOS News page
   * Language: PHP
   * Mentor: Jim Hall
   * Description: moving off the old code, and promoting the new News code as the basis of the front page news feed. This will require some refactoring of the existing News code, since it's a little kludgy. It's not very big code (it just displays a news feed, using MagpieRSS as the RSS aggregator) and should be do-able within an hour. The FreeDOS News page should display a feed of all news items from the SourceForge project news RSS, at [http://sourceforge.net/p/freedos/news/feed](http://sourceforge.net/p/freedos/news/feed). The SourceForge RSS links back to items in the SourceForge news system (no surprise there) but I prefer to have the FreeDOS News page link back to items on the FreeDOS News page. For example, rather than having a FreeDOS News item link to [http://sourceforge.net/p/freedos/news/2014/09/carbonos-based-on-freedos](http://sourceforge.net/p/freedos/news/2014/09/carbonos-based-on-freedos) it should link to something like [http://www.freedos.org/news/?item=2014/09/carbonos-based-on-freedos](http://www.freedos.org/news/?item=2014/09/carbonos-based-on-freedos)
I wrote code to munge the SourceForge RSS to do this [http://www.freedos.org/news/rss.php](http://www.freedos.org/news/rss.php) but it was a quick effort, and I never went back to completely update the FreeDOS News page to use the new code. I'm still using a kludge mix of old and new code, so FreeDOS News items aren't actually linking back to the FreeDOS News page.





### Looking for more projects? Not sure where to start? Here are some more resources:

[Finding A Project](https://openhatch.org/wiki/Open_Source_Comes_to_Campus/Curriculum/Finding_a_Project)

Here are some tasks well suited to newcomers:
* [Testing Setup Instructions](http://openhatch.github.io/open-source-comes-to-campus/lessons/newcomer-tasks/setup/#/) 
* [Improving Accessibility](http://openhatch.github.io/open-source-comes-to-campus/lessons/newcomer-tasks/accessibility/#/) 
* [Issue Tracker Cleaning](https://openhatch.org/w/index.php?title=Open_Source_Comes_to_Campus/Newcomer_Tasks/Issue_Tracker_Cleaning)