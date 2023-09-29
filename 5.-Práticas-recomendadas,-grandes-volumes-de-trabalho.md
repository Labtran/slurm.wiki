Considere colocar o trabalho relacionado em um único trabalho do Slurm com várias etapas de trabalho por motivos de desempenho e facilidade de gerenciamento. Cada trabalho do Slurm pode conter várias etapas de trabalho e a sobrecarga do Slurm para gerenciar as etapas de trabalho é muito menor do que a de trabalhos individuais.

As [matrizes de trabalhos ou job arrays](https://slurm.schedmd.com/job_array.html) são um mecanismo eficiente de gerenciamento de uma coleção de trabalhos em lote com requisitos de recursos idênticos. A maioria dos comandos do Slurm pode gerenciar matrizes de trabalhos como elementos individuais (tarefas) ou como uma única entidade (por exemplo, excluir uma matriz de trabalhos inteira em um único comando).

<p align="right">(<a href="#readme-top">back to top</a>)</p>


## MPI

MPI use depends upon the type of MPI being used. There are three fundamentally different modes of operation used by these various MPI implementations.

 - Slurm directly launches the tasks and performs initialization of communications through the PMI2 or PMIx APIs. (Supported by most modern MPI implementations.)

 - Slurm creates a resource allocation for the job and then mpirun launches tasks using Slurm's infrastructure (older versions of OpenMPI).

 - Slurm creates a resource allocation for the job and then mpirun launches tasks using some mechanism other than Slurm, such as SSH or RSH. These tasks are initiated outside of Slurm's monitoring or control. Slurm's epilog should be configured to purge these tasks when the job's allocation is relinquished. The use of pam_slurm_adopt is also strongly recommended.

Os links para instruções de uso de diversas variedades de MPI com o Slurm são fornecidos abaixo.


- [Intel MPI](https://slurm.schedmd.com/mpi_guide.html#intel_mpi)
- [MPICH2](https://slurm.schedmd.com/mpi_guide.html#mpich2)
- [MVAPICH2](https://slurm.schedmd.com/mpi_guide.html#mvapich2)
- [Open MPI](https://slurm.schedmd.com/mpi_guide.html#open_mpi)