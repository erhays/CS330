# CS330 – Computer Graphics & Visualization

## Final Project Reflection

### Design Approach

One of the main differences when designing real-world scenes in OpenGL is that the quality of your finished product is dependent on its ability to represent the physical world. This puts constraints on certain aspects of the design and forces you to approach problems strategically. It also draws on your creativity as a designer. Knowing when to take creative license and when not to is key.

The design process I used for this project was very traditional and rigid. Due to the time constraints, I did not have the ability to go back and revise the original design even when challenges arose. Instead, I had to come up with solutions for such challenges in situ. For example, the baseball cap object was difficult to replicate given the primitive shape library that was provided. So, I had to get the best representation possible using the shapes provided. The end result was not perfect but ended up satisfying the project requirements. This ability to be flexible and creative in your approach is something that I will lean on in the future.

### Development Approach

I wanted to make the code for this project as modular and reusable as possible. This meant standalone functions and global constants wherever possible. I ended up refactoring certain sections of the code as it was taking shape to promote separation of concerns.

Each phase of the project was broken down into its own scope of requirements that allowed for heavy iteration and constant improvement. Breaking the large project into more manageable chunks helped to develop the program little by little over time until all requirements were satisfied.

Many challenges were encountered that required knowledge and techniques that were new to me. For example, switching orthographic views using a single key required that the state of the **O** key was stored on every frame. This allowed me to detect the state on the previous frame and prevent a single key press from switching the view more than once. Anytime I was confronted with a new technical concept, I made sure to understand its mechanics fully before implementing it.

### Final Thoughts

Among the skills and experience gained through this course, I think that the ability to solve challenging real-world problems with creative solutions will be the most valuable as I move forward. It's also extremely rewarding to see your work come to life in such a visual way. Trial and error is one of the best ways to learn something new. I'll remember that every challenge is an opportunity to grow as a student.

There are many techniques that I used during this course that can be directly applied to a career in tech:

- **Vectors and transformations** – Working with vectors and applying transformations in multidimensional space applies directly to work in machine learning and artificial intelligence.
- **Resource management** – OpenGL forces you to think about memory as a constraint and carefully manage resources such as textures, VAOs, and VBOs.
