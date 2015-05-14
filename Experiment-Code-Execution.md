##Overview

The experiment is facilitated on one client machine and the work is done on several servers. The client machine would handle genetic operations and population generation, sending off alignments to the work servers. This experiment was performed on the WWU compute cluster on 10 work nodes (where the work servers ran) and one head node (where the client was run). The client entry point is in the [Experiment](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/cuneiform/Experiment.java) class. The server entry point is in the [Genetic Server](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/genetics/GeneticServer.java) class. RMI was used to manage server/client communication.

##Client Operation

This is an outline of the primary class interactions in the course of the experiment. Essentially this is a simplified runtime path.

###[Experiment](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/cuneiform/Experiment.java)
* Generate Initial Population

while(true){
* Live(cur_gen) -> Calculate fitness for current generation
* Genetic Operations -> Create the next generation
* Reporting 

}

###Live(cur_gen)
* Get sample
* Send cur_gen, sample to [Load Balancer](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/client/LoadBalancer.java) -> Distribute cur_gen (Citizens) across work servers (Coal Mines).
* Save progress
* Join -> Wait for all the citizens to finish.
* Gather info 


###[Load Balancer](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/client/LoadBalancer.java)
foreach (Citizen in cur_gen) {
* Select [Coal Mine](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/client/CoalMine.java) (server)
* Send to [Coal Mine](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/client/CoalMine.java)

}

###[Coal Mine](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/client/CoalMine.java)
* Make [Mine Cart](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/client/MineCart.java) for Citizen. -> A thread that will send the citizen to the actual work server and set a flag when the Citizen is done.

Note: A Coal mine represents a connection to a work server. Work is not done in the Coal Mine.

##Server Operation
 
Once the Client has sent us work via a Mine Cart, the work is actually done. 

###[Genetic Server](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/tst/genetics/GeneticServer.java)
* Divide work up and distribute to threads in thread pool
* Send the work to a [Callable Date Extractor](https://github.com/ZacharyWFox/wwucsseniorprojectcuneiform/blob/master/src/cuneiform/CallableDateExtractor.java) -> This will perform sequence alignments with the citizen's matrix and return a list of the guesses it made.
* Join -> Everything's finished
* Evaluate Fitness -> How many guesses were correct, and how confident is the guess?
* Return fitness score

This is where the stack begins to get smaller. The Mine Cart will flag that it is done, the Coal Mine will flag that the server has no more work and is thus done, and the Experiment will eventually see that all the Coal Mines are finished. It will do genetic operations to create the newer and better generation, write to files that show how well this generation did, and then start over again.



