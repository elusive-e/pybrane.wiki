Below you can find the direction PyBRANE is headed into! If anyone from Princeton is reading this, HYPEEEEE!!!
# **Some news**
* I recently went to the First Annual Princeton Molecular Biology Outreach Program Science Fair.
* I didn't win anything, but the feedback I got was very encouraging
* The Campus is literally soooooo pretty like it was worth all the work
# Princeton Abstract:
Computational chemistry has made an immeasurable amount of contributions, such as speeding up the time to discover effective, new, drugs, and exploring how molecules interact. Computational chemistry is a critical field that drives innovation, but it is inaccessible to those who have the newest and groundbreaking ideas. Existing software costs thousands of dollars, or requires an institutional email for a free license, both of which are hard to access for high school students, people who grow into the next generation of innovators. GROMACS, for example, is free and open source but requires deep Linux and Windows subsystem knowledge that few chemists possess. CHIMERA and CHARMM are thousands of dollars for researchers unassociated with an institution, such as high schoolers looking to do complex biochemistry experiments. In order to combat this inequity, the researcher created a program to explain concepts fundamental to computational chemistry in a beginner-friendly way. A prototype is available on GitHub, and despite notable bugs and incomplete features, the program presents an opportunity to launch a discussion for further improvements and contributions to the field.
# Development Roadmap
* We are here➡️0.0.3: First release 
* 0.0.5: AMBER tools intergration
* 0.0.7 OpenAI intergration
* 0.0.9 Debug Atom selection
* 0.1.0 All features complete
* 0.1.5 Additional customization
* 0.2.0 Michael 95% success rate
# New Research Plan and Developments
## Questions/Hypotheses
> Research Question(s): How can technical barriers and knowledge barriers be removed in computational chemistry in order to increase usage and access in high school environments? How can information best be structured in order to increase accessibility for high school students in computational chemistry?
> Hypotheses: Creating web-based solutions using google collaboratory or other code sharing platforms will balance functionality with usability for beginners. Embellishing the information regarding PyBRANE and writing articles about common topics in the field in plain language will reduce barriers to entry into computational chemistry. Breaking down information into manageable, specific, and relevant pieces onto the code wiki will allow for richness and minimalism, providing topical content about the issue discussed.
> Engineering Goals: Design a pipeline to let PyBRANE run on bad hardware and with as little cost as possible to the user. Create an intuitive layout that minimizes the command line, increasing productivity and confidence in computational chemistry programs. Develop a space for articles and information for beginners to become acquainted with the program and computational chemistry in plain language, with resources to expand knowledge.
> Expected outcomes: PyBRANE version 2.0 or above will effectively achieve the goals outlined and will have a 95% success rate for set tasks, opening the door to feedback for future innovations and feedback.
# Procedures
## Creating AI Chatbot (MIChAEL)
> * Register for an OpenAPI key
> * Create data set for training
> * Write sample questions and answers
> * Train model on data
> * Integrate API into the chatbot window of program
> * Test use cases and refine
## Integrating AMBER:
> * Download Ambertools package using Miniconda 
> * Access Ambertools documentation 
> * Run example code to verify installation
> * Integrate amber into environment 
> * Create new visual menus
> * Create an article for access of amber via command line
## DeBugging Analysis and Simulation:
### Simulation Debugging:
> * Using OpenMM “cookbook”, attempt simulations with OpenMM, accessing via GUI
> * Evaluate the output through cookbook code and visually through visualization with YASARA
> * Fix errors and pitfalls, utilize ChatGPT if error code cannot be found via ordinary means
### Analysis Debugging:
> * Verify atoms and bond selection
> * Pass selected bond or atom through calculation backend through OpenMM, RdKit, and/or AMBER
> * Verify graph output and accuracy, as well as update options
> * Create settings for labels, scale, and colors
## Embellish features:
> * Finish the auto-animate feature in the Analytical viewer
> * Using algorithm to find center of mass, rotate the molecule on its axis
> * Finish view style change
> > * Ball and Stick (for connections between atoms)
> > * Stick (for connections between atoms)
## Creating content and tutorials:
> * Creating a youtube channel 
> * Creating videos on setting up program, using features
> * Adding more articles onto the GitHub were a wiki can be housed 
