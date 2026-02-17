# repo1
# Recursive Python function to solve the tower of hanoi
def TowerOfHanoi(n , source, destination, auxiliary):
if n==1:
print (&quot;Move disk 1 from source&quot;,source,&quot;to destination&quot;,destination)

return
TowerOfHanoi(n-1, source, auxiliary, destination)
print (&quot;Move disk&quot;,n,&quot;from source&quot;,source,&quot;to destination&quot;,destination)
TowerOfHanoi(n-1, auxiliary, destination, source)
# Driver code
n = int(input(&quot;Enter the positive value for n: &quot;))
TowerOfHanoi(n,&#39;A&#39;,&#39;B&#39;,&#39;C&#39;)
# A, C, B are the name of rods
