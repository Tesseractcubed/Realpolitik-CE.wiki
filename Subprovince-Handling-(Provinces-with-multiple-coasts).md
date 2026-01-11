I've got, what I think, is a new and useful method of handling coasts.

One of the primary challenges of handling provinces with two or more coasts is how both the province itself and the multiple coasts need to be considered, and only one unit can be in all of these different co-located subprovinces. Most implementations of this I have seen code subprovinces as children of the main province, or at the same level as the main province.

I propose we treat fleet movement involving coasts as follows:
* Subprovince (coast) adjacencies are stored separately from the main province's adjacencies (meaning the main province has adjacencies that encompass possible movement from and to all coasts).
* When moves come to adjudicate, the fleet's move are altered according to the subprovince (either moving from or moving to), removing the unallowed moves from the main province(s).
* Supports also follow the modified adjacencies.

The goal of this is to separate coasts from basic adjacencies, to make map parsing algorithms slightly better for the more general case, and allow subprovince logic to work on other unit types beyond fleets (although I know of no other use case)