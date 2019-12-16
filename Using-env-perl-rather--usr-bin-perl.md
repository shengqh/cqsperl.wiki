After module load perl, the actual perl location may not be /usr/bin/perl. The script with following header may not work well.

```
#!/usr/bin/perl
```

We can replace it with following line to force it to use actual perl.

```
#!/usr/bin/env perl
```
