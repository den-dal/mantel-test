# mantel-test
````
install.packages("geosphere")
library(vegan)
library(ggplot2)
library(geosphere)
setwd("D:/Marine_Iguanas_Project/MARINE_IGUANAS/SECOND PAPER 2025/rbcL")
list.files()

#### for input file "OTU_lat_long.csv":
#### samples in rows
#### columns: Sample	Marine_iguana_subspecies	Year	Ecoregion	Island	Location	Latitude	Longitude and then all OTUs (reads)

df = read.csv("OTU_lat_long.csv", header= TRUE)

# === Filter to the island of interest ===
df <- subset(df, Island == "WOLF")

#abundance data frame
abund = df[,9:ncol(df)]
#longitude and latitude 
geo = data.frame(df$Longitude, df$Latitude)
#abundance data frame - bray curtis dissimilarity
dist.abund = vegdist(abund, method = "bray")
#geographic data frame - haversine distance 
d.geo = distm(geo, fun = distHaversine)
dist.geo = as.dist(d.geo)
#abundance vs geographic 
abund_geo  = mantel(dist.abund, dist.geo, method = "spearman", permutations = 9999, na.rm = TRUE)
warnings()
abund_geo
 ````
# scatter plot
````
aa = as.vector(dist.abund)
gg = as.vector(dist.geo)
#new data frame with vectorized distance matrices
mat = data.frame(aa,gg)

#abundance vs geographic distance
mm = ggplot(mat, aes(y = aa, x = gg/1000)) + 
  geom_point(size = 3, alpha = 0.5) + 
  labs(x = "Physical separation (km)", y = "Bray-Curtis Dissimilarity") + 
  theme( axis.text.x = element_text(face = "bold",colour = "black", size = 12), 
         axis.text.y = element_text(face = "bold", size = 11, colour = "black"), 
         axis.title= element_text(face = "bold", size = 14, colour = "black"), 
         panel.background = element_blank(), 
         panel.border = element_rect(fill = NA, colour = "black"))
mm
### with regresion line
mm = ggplot(mat, aes(y = aa, x = gg/1000)) + 
  geom_point(size = 3, alpha = 0.5) +
  geom_smooth(method = "lm", colour = "black", alpha = 0.2) + 
  labs(x = "Physical separation (km)", y = "Bray-Curtis Dissimilarity") + 
  theme( axis.text.x = element_text(face = "bold",colour = "black", size = 12), 
         axis.text.y = element_text(face = "bold", size = 11, colour = "black"), 
         axis.title= element_text(face = "bold", size = 14, colour = "black"), 
         panel.background = element_blank(), 
         panel.border = element_rect(fill = NA, colour = "black"))
mm
````
