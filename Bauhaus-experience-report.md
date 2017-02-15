
Bauhaus has been an interesting toy but as more people have tried to use it, more shortcomings have become evident.

The python code that constructs the workflows is definitely not beautiful, and could be factored more nicely---that's not the scope of the critique here.  Rather, this is a critique of the fundamental design of the system, and the limitations imposed by using ninja.

Bauhaus needs to be replaced.  But I want to take the good bits and learn from the problems.


## Virtues of bauhaus approach

## Shortcomings of bauhaus design

1. Plotting is inflexible and slightly obtuse
  * Plots use "p_" style variables as-is, which make them sometimes-factors and sometimes-numeric
  * Condition names are taken as-is, making it impossible to view both cell-level variance (by giving each it's own name) and get sufficient coverage (by giving multiple cells a shared name) on small datasets

2. Plotting code is not easily accessible - hard-coded into scripts that are simple copied over.
  * Plotting code should probably exist in an independent library to allow users to re-run / tweak plots as needed

## Shortcomings of ninja job engine

1. **Weak handling of job failures**

    If a subtask fails, ninja does nothing to clean up any output the subtask may have produced.  This can leave things in an inconsistent state, where if we attempt to restart the workflow, it will think the subtask completed successfully (based on output file presence), and therefore won't rerun the subtask.  Without this feature, there is a heavy (and unrealistic) burden on the tools to only write the output files at successful completion (using a temporary file in the interim).

    _Good_ workflow engines (snakemake, bpipe...) have a transactional model, where they will automatically delete invalid output files on job failure.
   
    
2. **Difficulties with "incremental" changes to condition table or workflow**

   We sometimes find ourselves wanting to quit partway through, tweak an option (for example, the SGE queue), and resume.  Ninja, meaning well, sees that the rules have effectively changed and considers this grounds for invalidating and rerunning.  This is generally not what we want---when we do manual edits to the jobscript, it's usually to fix a failure at step n, and we don't want to rerun previous steps (if we wanted that, we would delete the directory and start over).

3. **No ability to "clean"**

   There's seems to be no in-built notion of "cleanup" in ninja.  This would be a rule I would have to implement.  Arguably this is as it should be, but at this point it'd be nicer to just have a job engine do it for me.

4. **No way to get nice timestamps**

   It seems there's no way to get timestamps of task start/end, which means we can't easily visualize the pipeline's execution over time.  Other workflow engines take this even further---for example Nextflow has a "timeline report", Cromwell has a GANTT view---a powerful visualization.

5. **No latency wait**

  In an SGE/NFS environment, it's a bit of a fact of life that job2 might not immediately observe a file created by job1.  To this end, workflow engines tailored to clusters include a native configurable "latency wait" capability.  There's no straightforward way to do that here.