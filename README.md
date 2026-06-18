const readline = require('readline');

// Initial sample data
const recipeBook = [
    {
        id: 1,
        title: "Spaghetti Carbonara",
        ingredients: ["Pasta", "Eggs", "Pecorino Romano", "Guanciale", "Black Pepper"],
        instructions: "Cook pasta. Fry guanciale. Mix eggs and cheese. Combine all with pasta water."
    },
    {
        id: 2,
        title: "Classic Pancakes",
        ingredients: ["Flour", "Milk", "Eggs", "Butter", "Baking Powder", "Sugar"],
        instructions: "Whisk dry ingredients. Mix in wet ingredients. Cook on a hot griddle until bubbly."
    }
];

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

function showMenu() {
    console.log("\n=== RECIPE MANAGER ===");
    console.log("1. View All Recipes");
    console.log("2. View a Specific Recipe");
    console.log("3. Add a New Recipe");
    console.log("4. Delete a Recipe");
    console.log("5. Exit");
    rl.question("\nChoose an option (1-5): ", handleMenuInput);
}

function handleMenuInput(choice) {
    switch (choice.trim()) {
        case '1':
            listRecipes();
            showMenu();
            break;
        case '2':
            viewRecipe();
            break;
        case '3':
            addRecipe();
            break;
        case '4':
            deleteRecipe();
            break;
        case '5':
            console.log("\nHappy cooking! Goodbye!");
            rl.close();
            break;
        default:
            console.log("\n❌ Invalid choice. Please enter a number between 1 and 5.");
            showMenu();
            break;
    }
}

function listRecipes() {
    console.log("\n--- Your Recipes ---");
    if (recipeBook.length === 0) {
        console.log("(No recipes found. Try adding one!)");
        return;
    }
    recipeBook.forEach(recipe => {
        console.log(`[ID: ${recipe.id}] ${recipe.title}`);
    });
}

function viewRecipe() {
    listRecipes();
    if (recipeBook.length === 0) return showMenu();

    rl.question("\nEnter the ID of the recipe you want to view: ", (idInput) => {
        const recipe = recipeBook.find(r => r.id === parseInt(idInput));
        if (recipe) {
            console.log(`\n📖 ${recipe.title.toUpperCase()}`);
            console.log("-----------------------------");
            console.log("Ingredients:");
            recipe.ingredients.forEach(ing => console.log(`  - ${ing}`));
            console.log("\nInstructions:");
            console.log(`  ${recipe.instructions}`);
        } else {
            console.log("\n❌ Recipe ID not found.");
        }
        showMenu();
    });
}

function addRecipe() {
    console.log("\n--- Add New Recipe ---");
    rl.question("Enter recipe title: ", (title) => {
        if (!title.trim()) {
            console.log("❌ Title cannot be empty.");
            return showMenu();
        }
        
        rl.question("Enter ingredients (comma-separated): ", (ingredientsInput) => {
            const ingredients = ingredientsInput.split(',').map(i => i.trim()).filter(i => i.length > 0);
            
            rl.question("Enter instructions: ", (instructions) => {
                const newId = recipeBook.length > 0 ? Math.max(...recipeBook.map(r => r.id)) + 1 : 1;
                
                recipeBook.push({
                    id: newId,
                    title: title.trim(),
                    ingredients,
                    instructions: instructions.trim()
                });
                
                console.log(`\n✅ "${title}" added successfully!`);
                showMenu();
            });
        });
    });
}

function deleteRecipe() {
    listRecipes();
    if (recipeBook.length === 0) return showMenu();

    rl.question("\nEnter the ID of the recipe to delete: ", (idInput) => {
        const index = recipeBook.findIndex(r => r.id === parseInt(idInput));
        if (index !== -1) {
            const deleted = recipeBook.splice(index, 1);
            console.log(`\n🗑️ Deleted recipe: "${deleted[0].title}"`);
        } else {
            console.log("\n❌ Recipe ID not found.");
        }
        showMenu();
    });
}

// Start the application
showMenu();