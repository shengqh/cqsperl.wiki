If you set /scratch/cqs/shengq2/jennifer/data as root and download the restricted SRA file to subfolder sra using prefetch, you have to perform fastq-dump under the root folder. Otherwise, fastq-dump will throw exception: the path cannot be opened as database or table.

```
my $config = performRNASeq_gatk_b37( $def, 0 );

#since we are working with restricted data, we have to perform fastq-dump inside of project root folder. 
#here the root folder is /scratch/cqs/shengq2/jennifer/data
$config->{sra2fastq}{target_dir} = "/scratch/cqs/shengq2/jennifer/data/sra2fastq";

performConfig($config);
```

