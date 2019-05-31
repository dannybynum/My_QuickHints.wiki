When constructing a vector containing multiple instances of a struct.
You cant access a vector with [#] until an element exists in the vector at that index. This line populates the [#] and then modifies it afterward

`Inside the for loop -> vector_name.pushback(struct_name());`

Example code:
`#include <vector>`  
`using std::vector;`  
`vector<Particle> initial_particles;`  
`for (int i = 0; i < my_num_particles; ++i) {`  

	  `initial_particles.push_back(Particle()); `  
          `initial_particles[i].id = i;`  
	  `initial_particles[i].x = dist_x(dwb_genit);`  