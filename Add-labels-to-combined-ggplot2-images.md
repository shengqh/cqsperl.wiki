```
grid.arrange(g2a, g2b, g2c, g2d, nrow = 2)
grid.text(label = c("A","B","C", "D"), 
          x = c(0.004, 0.5004, 0.004, 0.5004),
          y = c(0.97, 0.97, 0.47, 0.47), 
          just = c(0,0), 
          gp = gpar(col = "black", cex = 3, fontface = "bold", fontfamily = "serif"))
```