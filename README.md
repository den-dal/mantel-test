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
