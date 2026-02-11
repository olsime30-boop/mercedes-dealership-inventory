<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Mercedes-Benz Dealership Inventory</title>
<style>
  /* Reset & base */
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    background: #f5f5f7;
    color: #222;
  }

  header {
    background: #000;
    padding: 15px 30px;
    display: flex;
    align-items: center;
    gap: 15px;
  }
  header img { height: 40px; }
  header h1 { color: white; font-weight: 700; font-size: 1.8rem; }

  main {
    padding: 30px 50px;
    max-width: 1200px;
    margin: 0 auto;
    display: none; /* Hide main content until welcome is closed */
  }

  h2 {
    font-weight: 800;
    font-size: 2rem;
    margin-bottom: 20px;
    color: #111;
    border-bottom: 3px solid #d6aa00;
    padding-bottom: 10px;
  }

  /* Car Inventory Grid */
  .inventory {
    display: grid;
    grid-template-columns: repeat(auto-fill,minmax(340px,1fr));
    gap: 30px;
  }
  .car-card {
    background: white;
    border-radius: 12px;
    box-shadow: 0 10px 22px rgb(0 0 0 / 0.12);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transition: transform 0.25s ease;
  }
  .car-card:hover { transform: scale(1.03); }
  .car-image { width: 100%; height: 210px; object-fit: cover; }
  .car-info { padding: 18px 20px 24px; flex-grow: 1; display: flex; flex-direction: column; }
  .car-info h3 { margin: 0 0 5px 0; font-weight: 700; color: #222; }
  .car-price { font-weight: 700; color: #d6aa00; margin-bottom: 10px; }
  .car-info p { flex-grow: 1; font-size: 0.95rem; color: #555; line-height: 1.3; }
  .details-button {
    margin-top: 15px;
    align-self: flex-start;
    padding: 9px 16px;
    border: none;
    background-color: #d6aa00;
    color: black;
    font-weight: 700;
    border-radius: 6px;
    cursor: pointer;
    transition: background-color 0.3s ease;
    text-transform: uppercase;
  }
  .details-button:hover { background-color: #b68a00; }

  /* Modal for Car Details */
  .modal {
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background-color: rgba(0,0,0,0.65);
    display: none;
    justify-content: center;
    align-items: center;
    padding: 40px 15px;
    z-index: 1000;
  }
  .modal.active { display: flex; }
  .modal-content {
    background: white;
    border-radius: 14px;
    max-width: 800px;
    width: 100%;
    max-height: 90vh;
    overflow-y: auto;
    padding: 25px 30px;
    position: relative;
    box-shadow: 0 14px 38px rgb(0 0 0 / 0.3);
  }
  .modal-content img { width: 100%; border-radius: 10px; margin-bottom: 20px; }
  .modal-content h3 { margin-top: 0; font-size: 1.8rem; font-weight: 800; }
  .modal-price { font-weight: 700; color: #d6aa00; margin-bottom: 15px; }
  .modal-content p { font-size: 1rem; line-height: 1.5; color: #333; }
  .modal-close { position: absolute; top: 14px; right: 20px; font-size: 28px; font-weight: 700; color: #777; cursor: pointer; user-select: none; transition: color 0.2s ease; }
  .modal-close:hover { color: #000; }

  /* Welcome Modal */
  .welcome-modal {
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background-color: rgba(0,0,0,0.85);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 2000;
    flex-direction: column;
    color: white;
    text-align: center;
    padding: 20px;
  }
  .welcome-content {
    background: #000;
    padding: 40px 30px;
    border-radius: 12px;
    max-width: 500px;
  }
  .welcome-content h2 { margin-bottom: 20px; font-size: 2rem; }
  .welcome-content p { margin-bottom: 30px; font-size: 1rem; color: #ddd; }
  .welcome-button {
    padding: 12px 28px;
    border: none;
    background: #d6aa00;
    color: #000;
    font-weight: 700;
    border-radius: 6px;
    cursor: pointer;
    text-transform: uppercase;
    font-size: 1rem;
    transition: background 0.3s ease;
  }
  .welcome-button:hover { background: #b68a00; }

  @media (max-width: 600px) {
    main { padding: 20px 15px; }
    .car-card { flex-direction: column; }
    .car-image { height: 180px; }
  }
</style>
</head>
<body>

<!-- Welcome Modal -->
<div class="welcome-modal" id="welcomeModal">
  <div class="welcome-content">
    <h2>Welcome to Mercedes-Benz Dealership</h2>
    <p>Explore our premium inventory of luxury cars and find your perfect ride.</p>
    <button class="welcome-button" id="enterButton">Enter</button>
  </div>
</div>

<header>
  <img src="https://cdn.vectorstock.com/i/1000v/03/74/mercedes-benz-brand-logo-symbol-with-name-white-vector-46100374.jpg" />
  <h1>Mercedes-Benz Dealership Inventory</h1>
</header>

<main id="mainContent">
  <h2>Explore Our Premium Mercedes-Benz Models</h2>
  <div class="inventory">
    <!-- Car cards here (same as your original content) -->
  </div>
</main>

<!-- Modal for details -->
<div class="modal" id="modal">
  <div class="modal-content">
    <span class="modal-close" id="modalClose">&times;</span>
    <img id="modalImg" src="" alt="Car Image" />
    <h3 id="modalTitle">Title</h3>
    <div class="modal-price" id="modalPrice">$0</div>
    <p id="modalDesc">Description</p>
  </div>
</div>

<script>
  // Car Details Modal Logic
  const modal = document.getElementById("modal");
  const modalImg = document.getElementById("modalImg");
  const modalTitle = document.getElementById("modalTitle");
  const modalDesc = document.getElementById("modalDesc");
  const modalPrice = document.getElementById("modalPrice");
  const modalClose = document.getElementById("modalClose");

  const carsDetails = {
    sclass: { title:"S-Class Luxury Sedan", img:"https://upload.wikimedia.org/wikipedia/commons/4/4c/2021_Mercedes-Benz_S-Class_350d_3.0_Front.jpg", desc:`The Mercedes-Benz S-Class is the flagship luxury sedan, offering unparalleled comfort, cutting-edge technology, and exceptional craftsmanship. It features the latest driver-assistance systems, a refined interior with high-end materials, and powerful engine options including hybrid and AMG variants. Ideal for executives and luxury seekers who demand the best in class.`, price:"$110,000" },
    eqe: { title:"EQE Electric Sedan", img:"https://upload.wikimedia.org/wikipedia/commons/1/17/Mercedes-Benz_EQE_350%2B_AMG_Line_IMG_0960.jpg", desc:`The EQE is part of Mercedes-Benz's electric vehicle lineup, boasting a sleek, aerodynamic design and advanced electric powertrain technology. It offers long-range driving capability, rapid charging, and an ultra-modern interior featuring the MBUX Hyperscreen infotainment system, combining sustainability with luxury.`, price:"$75,000" },
    cclass: { title:"C-Class Sedan", img:"https://upload.wikimedia.org/wikipedia/commons/3/3f/Mercedes-Benz_C-Class_W206_IMG_0260.jpg", desc:`The C-Class is a compact executive sedan that delivers a perfect balance between performance, style, and comfort. It features a range of turbocharged engines, luxurious interiors, and innovative safety technologies, making it a favorite for drivers who want Mercedes-Benz quality in a smaller package.`, price:"$55,000" },
    eclass: { title:"E-Class Sedan", img:"https://upload.wikimedia.org/wikipedia/commons/9/9b/2021_Mercedes-Benz_E_350_4MATIC_–_NHTSA_02.jpg", desc:`The E-Class is known for its blend of elegance and advanced technology. It offers a smooth ride, semi-autonomous driving capabilities, and high-quality interior materials. It's ideal for those looking for a versatile executive sedan with premium features and comfort.`, price:"$70,000" },
    gle: { title:"GLE SUV", img:"https://upload.wikimedia.org/wikipedia/commons/0/0a/2020_Mercedes-Benz_GLE_450_4MATIC_2.jpg", desc:`The GLE is a mid-size luxury SUV that provides strong performance, spacious and flexible interiors, and state-of-the-art infotainment and safety features. Perfect for families and adventurers seeking comfort and versatility.`, price:"$80,000" },
    gls: { title:"GLS SUV", img:"https://upload.wikimedia.org/wikipedia/commons/1/14/2020_Mercedes-Benz_GLS_450_4MATIC_AMG_Line_2.jpg", desc:`The GLS is the flagship full-size SUV with three rows of luxury seating, advanced technology, and off-road capability. It combines power with comfort, making it ideal for larger families and those needing more space.`, price:"$100,000" },
    gclass: { title:"G-Class SUV", img:"https://upload.wikimedia.org/wikipedia/commons/f/f3/Mercedes-Benz_G-Class_W464_IMG_0007.jpg", desc:`The G-Class is the iconic luxury off-road vehicle known for its rugged design, advanced off-road systems, and a high-quality interior. It’s a status symbol with unparalleled all-terrain capabilities.`, price:"$140,000" },
    amggt: { title:"AMG GT Coupe", img:"https://upload.wikimedia.org/wikipedia/commons/9/99/2020_Mercedes-AMG_GT_R_Pro_IMG_0832.jpg", desc:`The AMG GT Coupe is a high-performance sports car engineered for speed, agility, and dynamic driving experience. It features a handcrafted V8 engine, aerodynamic design, and premium sport-focused interiors.`, price:"$150,000" }
  };

  document.querySelectorAll(".details-button").forEach(button => {
    button.addEventListener("click", () => {
      const model = button.getAttribute("data-model");
      const details = carsDetails[model];
      if (details) {
        modalTitle.textContent = details.title;
        modalImg.src = details.img;
        modalImg.alt = details.title;
        modalDesc.textContent = details.desc;
        modalPrice.textContent = details.price;
        modal.classList.add("active");
      }
    });
  });

  modalClose.addEventListener("click", () => { modal.classList.remove("active"); });
  modal.addEventListener("click", e => { if(e.target === modal){ modal.classList.remove("active"); } });

  // Welcome Modal Logic
  const welcomeModal = document.getElementById("welcomeModal");
  const enterButton = document.getElementById("enterButton");
  const mainContent = document.getElementById("mainContent");

  enterButton.addEventListener("click", () => {
    welcomeModal.style.display = "none";
    mainContent.style.display = "block";
  });
</script>

</body>
</html>
