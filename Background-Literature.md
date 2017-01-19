# Papers motivating provenance collection from a science perspective

**[A. M. Ellison. Repeatability and transparency in ecological research. Ecology, 91(9), September 2010.](http://harvardforest.fas.harvard.edu/sites/harvardforest.fas.harvard.edu/files/ellison-pubs/2010/ellison_2010_ecology.pdf)**
  Great motivation of the HF data provenance work.  Includes specific
  examples of ecology results where the data analysis used led to
  different results.

**[S. Miles, P. Groth, M. Branco, and L. Moreau. The requirements of recording and using provenance in e-science experiments. Journal of Grid Computing, 2005](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.109.2708&rep=rep1&type=pdf)**. In
  e-Science experiments, it is vital to record the experimental
  process for later use such as in interpreting results, verifying
  that the correct process took place or tracing where data came
  from. The documentation of a process that led to some data is called
  the provenance of that data, and a provenance architecture is the
  software architecture for a system that will provide the necessary
  functionality to record, store and use provenance data. However,
  there has been little principled analysis of what is actually
  required of a provenance architecture, so it is impossible to
  determine the functionality they would ideally support. In this
  paper, we present use cases for a provenance architecture from
  current experiments in biology, chemistry, physics and computer
  science, and analyse the use cases to determine the technical
  requirements of a generic, application-independent architecture. We
  propose an architecture that meets these requirements and evaluate a
  preliminary implementation by attempting to realise one of the use
  cases.


# Papers describing systems and tools similar to RDataTracker

**[B. S. Lerner and E. R. Boose. Rdatatracker: Collecting provenance in an interactive scripting environment. In Proceedings of TaPP ’14, Cologne, Germany, June 2014](https://www.usenix.org/system/files/conference/tapp2014/tapp14_paper_lerner.pdf)**.
  Scientific data provenance is often cited as a valuable tool for
  scientists to use to document their data collection and analysis
  processes, allowing improved understanding and sharing of data and
  results.  However, most software that supports data provenance
  requires scientists to adopt new technologies rather than adding
  these capabilities to technologies that scientists already use.  In
  this paper, we introduce RDataTracker, an R library that supports
  the collection of provenance data from executed R scripts.

**[Elaine Angelino et al. StarFlow: A Script-Centric Data Analysis Environment](https://dash.harvard.edu/handle/1/4797264)**.
This paper describes a Python-based system that is quite similar in spirit to RDataTracker. It uses a combination of static and dynamic analysis to track dependencies and do "auto-updating" of results, by determining what has changed that might affect the output.

**[Philip Guo et al. IncPy: Automatic memoization for Python](http://www.pgbovine.net/publications/IncPy-memoization-in-Python-interpreter-preliminary_TaPP-2010.pdf)**.
This paper describes the incremental Python interpreter that uses a somewhat different approach to save recomputation. There is a later version of the system described in [Using Automatic Persistent Memoization to Facilitate Data Analysis Scripting](Using Automatic Persistent Memoization to Facilitate Data Analysis Scripting) and there is a [web site](http://www.pgbovine.net/incpy.html) that gives a high level overview. Here is the [github repository](https://github.com/pgbovine/IncPy).

The following 2 papers are on CXXR (http://www.cs.kent.ac.uk/projects/cxxr), an implementation of an R interpreter that collects provenance.  They provide a couple of functions to examine the provenance, but the provenance is not saved after R exits.

**[A. Runnalls and C. Silles. Provenance tracking in R. In Proceedings of the 4th International Conference on Provenance and Annotation of Data and Processes, IPAW’12, pages 237–239, Berlin, Heidelberg, 2012. Springer-Verlag.
] (http://dx.doi.org/10.1007/978-3-642-34222-6_25)**. This poster describes current progress and issues in introducing provenance-tracking facilities into the CXXR implementation of the R statistical computing environment.

**[C. A. Silles and A. R. Runnalls. Provenance-awareness in R. In IPAW, pages 64–72, 2010.
] (http://dx.doi.org/10.1007/978-3-642-17819-1_8)**. It is generally acknowledged that when, in 1988, John Chambers and Richard Becker incorporated the S AUDIT facility into their S statistical programming language and environment, they created one of the first provenance-aware applications. Since then, S has been spiritually succeeded by the open-source R project; however, R has no such facility for tracking provenance. This paper looks at how provenance-awareness is being introduced to CXXR, a variant of the R interpreter designed to allow creation of experimental R versions. We explore the issues surrounding recording, representing, and interrogating provenance information in a command-line driven interactive environment that utilises a lazy functional programming language. We also characterise provenance information in this domain and evaluate the impact of adding facilities for provenance tracking.

**[Z. Liu and S. Pounds. An r package that automatically collects and archives details for reproducible computing. BMC Bioinformatics, 15(138), 2014.](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.667.4400&rep=rep1&type=pdf)**. The rctrack package uses the trace function to temporarily embed detail collection procedures into functions that read files, write files, or generate random numbers so that no special modifications of the primary R program are necessary. At the conclusion of the analysis, rctrack uses these details to automatically generate a read only archive of data files, program files, result files, and other details needed to recapitulate the analysis results. Information about this archive may be included as an appendix of a report generated by Sweave or knitR. Here, we describe the usage, implementation, and other features of the rctrack package. The rctrack package is freely available from http://www.stjuderesearch.org/site/depts/biostats/rctrack under the GPL license.

**[Slaughter, P., Jones, M.B., Jones, C.: recordr: provenance tracking for R (2016).](https://github.com/NCEAS/recordr)**  The recordr R package provides an automated way to capture data provenance for R scripts and console commands without the need to modify existing R code. The provenance that is captured during an R script execution includes information about the script that was run, files that were read and written, and details about the execution environment at the time of execution. R code, Input files and generated files from every script execution, or "run", can be efficiently archived so that these past versions of files can be retrieved for a run in order to investigate previous versions of processing or analysis, support reproducibilty, and provide an easy way to publish data products and all files that contributed to those products to a data repository such as the DataONE network.

# May be useful later down the line
**[Lucian Carata et al. IPAPI: Designing an Improved Provenance API](https://www.cl.cam.ac.uk/research/dtg/www/files/publications/public/lc525/tapp13-final4.pdf)**.
We investigate the main limitations imposed by existing
provenance systems in the development of provenanceaware
applications. In the case of disclosed provenance
APIs, most of those limitations can be traced back to the
inability to integrate provenance from different sources,
layers and of different granularities into a coherent view
of data production.
We consider possible solutions in the design of an
Improved Provenance API (IPAPI), based on a general
model of how different system entities interact to generate,
accumulate or propagate provenance. The resulting
architecture enables a whole new range of provenance
capture scenarios, for which available APIs do not provide
adequate support.
Note: some interesting idea.

**[Peter Macko and Margo Seltzer. A General-Purpose Provenance Library](https://www.usenix.org/system/files/conference/tapp12/tapp12-final9.pdf)**.
Most provenance capture takes place inside particular
tools – a workflow engine, a database, an operating system,
or an application. However, most users have an existing
toolset – a collection of different tools that work
well for their needs and with which they are comfortable.
Currently, such users have limited ability to collect
provenance without disrupting their work and changing
environments, which most users are hesitant to do. Even
users who are willing to adopt new tools, may realize
limited benefit from provenance in those tools if they do
not integrate with their entire environment, which may
include multiple languages and frameworks.
We present the Core Provenance Library (CPL), a
portable, multi-lingual library that application programmers
can easily incorporate into a variety of tools to collect
and integrate provenance. Although the manual instrumentation
adds extra work for application programmers,
we show that in most cases, the work is minimal,
and the resulting system solves several problems that
plague more constrained provenance collection systems.

**[Devin Pohly et al. Hi-Fi: Collecting High-Fidelity Whole-System Provenance](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.637.2108&rep=rep1&type=pdf)**
Data provenance—a record of the origin and evolution of data in
a system—is a useful tool for forensic analysis. However, existing
provenance collection mechanisms fail to achieve sufficient breadth
or fidelity to provide a holistic view of a system’s operation over
time. We present Hi-Fi, a kernel-level provenance system which
leverages the Linux Security Modules framework to collect high-
fidelity whole-system provenance. We demonstrate that Hi-Fi is
able to record a variety of malicious behavior within a compromised
system. In addition, our benchmarks show the collection
overhead from Hi-Fi to be less than 1% for most system calls and
3% in a representative workload, while simultaneously generating
a system measurement that fully reflects system evolution. In this
way, we show that we can collect broad, high-fidelity provenance
data which is capable of supporting detailed forensic analysis.

**[Adam Bates et al. Trustworthy Whole-System Provenance for the Linux Kernel](https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-bates.pdf)**
In a provenance-aware system, mechanisms gather
and report metadata that describes the history of each object
being processed on the system, allowing users to understand
how data objects came to exist in their present
state. However, while past work has demonstrated the
usefulness of provenance, less attention has been given
to securing provenance-aware systems. Provenance itself
is a ripe attack vector, and its authenticity and integrity
must be guaranteed before it can be put to use.
We present Linux Provenance Modules (LPM),
the first general framework for the development of
provenance-aware systems. We demonstrate that LPM
creates a trusted provenance-aware execution environment,
collecting complete whole-system provenance
while imposing as little as 2.7% performance overhead
on normal system operation. LPM introduces new mechanisms
for secure provenance layering and authenticated
communication between provenance-aware hosts, and
also interoperates with existing mechanisms to provide
strong security assurances. To demonstrate the potential
uses of LPM, we design a Provenance-Based Data
Loss Prevention (PB-DLP) system. We implement PBDLP
as a file transfer application that blocks the transmission
of files derived from sensitive ancestors while
imposing just tens of milliseconds overhead. LPM is the
first step towards widespread deployment of trustworthy
provenance-aware applications.

**[Thomas Pasquier et al. Information Flow Audit for PaaS clouds](http://www.cl.cam.ac.uk/research/srg/opera/publications/papers/2016-IC2Eclaw.pdf)**.
With the rapid increase in uptake of cloud services,
issues of data management are becoming increasingly prominent.
There is a clear, outstanding need for the ability for specified
policy to control and track data as it flows throughout cloud
infrastructure, to ensure that those responsible for data are
meeting their obligations.
This paper introduces Information Flow Audit, an approach
for tracking information flows within cloud infrastructure. This
builds upon CamFlow (Cambridge Flow Control Architecture), a
prototype implementation of our model for data-centric security
in PaaS clouds. CamFlow enforces Information Flow Control
policy both intra-machine at the kernel-level, and inter-machine,
on message exchange. Here we demonstrate how CamFlow can
be extended to provide data-centric audit logs akin to provenance
metadata in a format in which analyses can easily be automated
through the use of standard graph processing tools. This allows
detailed understanding of the overall system. Combining a continuously
enforced data-centric security mechanism with meaningful
audit empowers tenants and providers to both meet and
demonstrate compliance with their data management obligations.

**[Peng Chen et al. Analysis of Memory Constrained Live Provenance](https://scholarworks.iu.edu/dspace/bitstream/handle/2022/20809/streamProv.pdf)**
We conjecture that meaningful analysis of large-scale provenance
can be preserved by analyzing provenance data in limited memory
while the data is still in motion; that the provenance needs not be fully
resident before analysis can occur. As a proof of concept, this paper de-
fines a stream model for reasoning about provenance data in motion for
Big Data provenance. We propose a novel streaming algorithm for the
backward provenance query, and apply it to the live provenance captured
from agent-based simulations. The performance test demonstrates high
throughput, low latency and good scalability, in a distributed stream
processing framework built on Apache Kafka and Spark Streaming.

**[Akoush et al. HadoopProv: Towards Provenance As A First Class Citizen In MapReduce](https://www.cl.cam.ac.uk/~sa497/paper-tapp.pdf)**
We introduce HadoopProv, a modified version of Hadoop
that implements provenance capture and analysis in
MapReduce jobs. It is designed to minimise provenance
capture overheads by (i) treating provenance tracking in
Map and Reduce phases separately, and (ii) deferring
construction of the provenance graph to the query stage.
Provenance graphs are later joined on matching intermediate
keys of the Map and Reduce provenance files. In
our prototype implementation, HadoopProv has an overhead
below 10% on typical job runtime (<7% and <30%
average temporal increase on Map and Reduce tasks respectively).
Additionally, we demonstrate that provenance
queries are serviceable in O(klog(n)), where n is the number
of records per Map task and k is the set of Map tasks
in which the key appears.

**[Akoush et al. Recomputation-based data reliability for MapReduce using lineage](http://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-888.html)**
Ensuring block-level reliability of MapReduce datasets is expensive due to the spatial overheads of replicating or erasure coding data. As the amount of data processed with MapReduce continues to increase, this cost will increase proportionally. In this paper we introduce Recomputation-Based Reliability in MapReduce (RMR), a system for mitigating the cost of maintaining reliable MapReduce datasets. RMR leverages record-level lineage of the relationships between input and output records in the job for the purposes of supporting block-level recovery. We show that collecting this lineage imposes low temporal overhead. We further show that the collected lineage is a fraction of the size of the output dataset for many MapReduce jobs. Finally, we show that lineage can be used to deterministically reproduce any block in the output. We quantitatively demonstrate that, by ensuring the reliability of the lineage rather than the output, we can achieve data reliability guarantees with a small storage requirement.
