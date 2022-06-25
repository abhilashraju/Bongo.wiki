Welcome to the Bongo wiki!
# Managing Requirement
  What is the primary purpose of the software? The answer varies depending on whom you ask. Majority of answers will be, Software is about implementing requirement in order automate otherwise a manual process.From a programme manager or a business leader's point of view this seems to a correct answer. Ultimately it's all about return of investment(ROI). So they tend to give more focus on managing the requirements, understanding the details and nuances of concrete use case at hand.
# Managing Complexity
  But for an architect it is about managing the complexity. He/She has more parameters to think about other than the concrete use case at hand. He should be able to extract just the essence of the requirement (Abstraction) in order to identify the patten of the problem.He should be able to search in his tools box to see if anything readily available or something can be adaptable in order to solve the problem(Architecture and design patterns). He should be aware of the fact that every requirement is transient in nature, which means the software should be able to cop with future changes in the requirements(Scalability).
# Power of Abstraction 
 Implementing software in terms of abstraction will greatly help an architect in managing complexities effectively.Abstractions help him to think about the problem clearly, in other words, it gives better clarity on the complexity.A solution for an abstracted problem end up in creating reusable components.Thus enhansing his tools box by adding the new tool he just discovered, helping him ready for future similar problems.

# Reusable Components
  Abstracting process helps us to decompose higher level abstraction into much smaller levels ones and hence discovers newer abstraction. This generates much simpler smaller reusable components. This is the top down approach and it happens at the analysis part of problem solving. The end result of the process is potential candidates for smaller , simpler reusable components. Now our synthesis process starts.This is the bottom up approach. Here we try identify the ways in which these smaller reusable components can be fitted together.Again the power of abstraction helps us to identify natural connector(APIs) for the parts. We iterate both top down and bottom up phase several times before settle down with the essential set of reusable components. Once those part are available, it is a relatively easy process to build complex software from those parts. 

# Scalability
  If we succeed in identifying the essential abstractions(reusable components) and natural uniform connector(APIs) between them, then we are ready for addressing the scaleability part of the software. Usually it is just a replacement of one or more small components for another ones. We should not under estimate the power of having a generic connector(APIS) in order to achieve this. 

# Connectors
  Identifying reusable components is only a half of the story. Remaining half is in identifying the essential set of connectors between them. Smaller the set is the better. More general the connector is the better.  It is better to explain the concept with an example.
In mathematics we make complex computational expressions just by using +,-,*,/,d/dx and integral operators. These operators are so generic that it takes arbitrary expression involving same operator as it operands. Thus we build complex expression from lesser complex ones in a recursive manner using the generic operators mentioned above. We all know that how powerful mathematic is in encoding worlds complex natural phenomena's in mathematical expressions. 

# Structured Programming 
 Identifying well defined concise set of generic operators is the key to express the complex world in human readable format. The same is applicable to software as well. The fathers of computer science already knew about this. As every other discipline, computer programmes started with ad-hoc language  semantics and unstructured programming practises. The "Go to" statements were omni present in software . Human has to run the 

