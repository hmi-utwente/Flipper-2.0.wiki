Welcome to the Flipper-2.0 wiki!

# Introduction
Flipper 2.0 is a simple, template-based library for specifying dialogue rules for dialogue systems. Using XML-templates, you can describe the preconditions, effects and behaviours of dialogue rules. It's an information-state based engine mainly used for creating dialogues and interaction with social agents and robots. It's an update from the original Flipper, found here: https://github.com/ARIA-VALUSPA/Flipper.

Flipper 2.0 is used in the ARIA-VALUSPA project http://www.aria-agent.eu/ as dialogue engine for a virtual agent and in the Snoozle project.

# Main additions
* JavaScript can be used in the dialogue templates
* Real-time editing of XML-templates (beta)
* Easier use of Java classes

# Requirements
* Java 1.7 or greater
* Apache Maven

# Installation
Integrating the library in your own project Flipper is meant to be integrated in your own project. When integrating it into a project, the user needs to take care of the input (filling a datastructure called the 'Information State'), writing the templates, and creating classes that perform the output specified in the templates.

# Get Started


# Related papers
Ter Maat, M., & Heylen, D. (2011, September). Flipper: An information state component for spoken dialogue systems. In International Workshop on Intelligent Virtual Agents (pp. 470-472). Springer, Berlin, Heidelberg.

Kolkmeier, J., Bruijnes, M., Reidsma, D., & Heylen, D. (2017, August). An asap realizer-unity3d bridge for virtual and mixed reality applications. In International Conference on Intelligent Virtual Agents (pp. 227-230). Springer, Cham.

Vroon, J., Zaga, C., Davison, D., Kolkmeier, J., & Linssen, J. (2017, March). Snoozle--A Robotic Pillow That Helps You Go to Sleep: HRI 2017 Student Design Competition. In Proceedings of the Companion of the 2017 ACM/IEEE International Conference on Human-Robot Interaction (pp. 399-400). ACM.