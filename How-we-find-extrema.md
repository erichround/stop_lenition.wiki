In the paper we describe the principles we use to demarcate segments, a crucial element of which is finding extrema in functions of intensity, and change in intensity, with respect to time. This is a quick explanation of how we do so.

Finding extrema involves some careful balancing, in order that the algorithm neither: 
1. gets stuck in a trivial local extremum while missing a more pronounced one nearby, nor 
2. keeps searching ever rightwards for more pronounced extrema far beyond the segment’s end. 

To implement this, a general extremum-finding algorithm searches to the left or right as appropriate, sampling _v(t)_ (for intensity velocity extrema) or _i(t)_ (for intensity extrema) at time steps of 0.001s, pausing at the first local extremum it encounters. To ensure it does not get trivially stuck, it then checks within a 0.01s window beyond that local extremum, for the presence of yet more extreme points, and if these are found, the search process is iterated. This continues until an extremum is identified, whose value of _i(t)_ or _v(t)_ is not exceeded in the adjacent 0.01s window. By this procedure, we found that the algorithm struck the balance we desired.