import { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

export default function AlphaBikeShop() {
  const [selectedProduct, setSelectedProduct] = useState(null);
  const [showCategories, setShowCategories] = useState(false);
  const [selectedCategory, setSelectedCategory] = useState("Todos");
  const [purchaseType, setPurchaseType] = useState("unidade");

  const [formData, setFormData] = useState({
    nome: "",
    telefone: "",
    cep: "",
    rua: "",
    bairro: "",
    cidade: "",
    estado: "",
    numero: "",
  });

  const categories = [
    "Banco","Freios","Guidao","Quadros","Pneus","Mesinhas","Pedivelas","Cubo","Suspensão","Garfo"
  ];

  // 👉 VOCÊ VAI ADICIONAR SEUS PRODUTOS AQUI
  const products = [
  {
    name: "Pneu Maxxis Hookworm",
    price: "R$ 100,00",
    pricePar: "R$ 170,00",
    category: "Pneus",
    image: "data:image/webp;base64,UklGRkRGAgBXRUJQVlA4WAoAAAAIAAAAvwMA/wQAVlA4IIhFAgDwCAudASrAAwAFPm0ylEgkIqGppdQsATANiWdr1ak8TS1en9C5"
  },
  {
    name: "Freio Deore XT",
    price: "R$ 180,00",
    pricePar: "R$ 300,00",
    category: "Freios",
    image: "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/..."
  },
  {
    name: "Funsea La Mafia",
    price: "R$ 100,00",
    category: "Banco",
    image: "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/..."
  },
  {
    name: "DDK 243 Modelo Antigo",
    price: "R$ 75,00",
    category: "Banco",
    image: "data:image/webp;base64,UklGRiIAAABXRUJQVlA4IC4AAABwAgCdASoQABAAPm0yl0iIiIiI"
  },
  {
    name: "Cubo Pro 7",
    price: "R$ 80,00",
    category: "Cubo",
    colors: ["Roxo"],
    image: "data:image/webp;base64,UklGRiIAAABXRUJQVlA4IC4AAABwAgCdASoQABAAPm0yl0iIiIiI"
  }
];

  const filteredProducts = selectedCategory === "Todos"
    ? products
    : products.filter(p => p.category === selectedCategory);

  const handleChange = async (e) => {
    const { name, value } = e.target;
    setFormData({ ...formData, [name]: value });

    if (name === "cep" && value.length === 8) {
      try {
        const res = await fetch(`https://viacep.com.br/ws/${value}/json/`);
        const data = await res.json();

        setFormData((prev) => ({
          ...prev,
          rua: data.logradouro || "",
          bairro: data.bairro || "",
          cidade: data.localidade || "",
          estado: data.uf || ""
        }));
      } catch {}
    }
  };

  const getFinalPrice = () => {
    if (!selectedProduct) return "";
    if (purchaseType === "par" && selectedProduct.pricePar) return selectedProduct.pricePar;
    return selectedProduct.price;
  };

  const handleWhatsApp = () => {
    const message = `🛒 *Novo Pedido - Alpha Bike*%0A%0A` +
      `📦 Produto: ${selectedProduct.name}%0A` +
      `📊 Tipo: ${purchaseType}%0A` +
      `💰 Valor: ${getFinalPrice()}%0A%0A` +
      `👤 Nome: ${formData.nome}%0A` +
      `📞 Telefone: ${formData.telefone}%0A%0A` +
      `📍 Endereço:%0A` +
      `Rua: ${formData.rua}, ${formData.numero}%0A` +
      `Bairro: ${formData.bairro}%0A` +
      `Cidade: ${formData.cidade}%0A` +
      `Estado: ${formData.estado}`;

    window.open(`https://wa.me/5599999999999?text=${message}`, "_blank");
  };

  return (
  <div className="min-h-screen bg-black text-white">

    {/* HEADER */}
    <div className="text-center py-10">
      <h1 className="text-4xl font-bold">ALPHA BIKE</h1>
      <p className="text-gray-400">Peças premium para sua bike</p>
    </div>

    {/* BOTÃO CATEGORIAS */}
    <div className="flex justify-center">
      <button
        onClick={() => setShowCategories(!showCategories)}
        className="bg-green-500 px-6 py-2 rounded-full"
      >
        Categorias
      </button>
    </div>

    {/* LISTA DE CATEGORIAS */}
    {showCategories && (
      <div className="flex flex-wrap justify-center gap-3 mt-4 px-6">
        <button onClick={() => setSelectedCategory("Todos")} className="border px-3 py-1 rounded-full">Todos</button>
        {categories.map(cat => (
          <button
            key={cat}
            onClick={() => {
              setSelectedCategory(cat);
              setShowCategories(false);
            }}
            className="border px-3 py-1 rounded-full"
          >
            {cat}
          </button>
        ))}
      </div>
    )}

    {/* PRODUTOS */}
    {!selectedProduct && (
      <div className="p-6 grid md:grid-cols-3 gap-6">
        {filteredProducts.map((product, i) => (
          <Card key={i} className="bg-zinc-900 border border-zinc-700">
            <CardContent className="p-4">
              <img src={product.image} alt={product.name} className="rounded mb-3 w-full h-40 object-cover" />
              <h2 className="text-xl font-extrabold text-white leading-tight tracking-wide drop-shadow-md">{product.name}</h2>
              <p className="text-green-400">{product.price}</p>
              <Button className="w-full mt-2 bg-green-500" onClick={() => setSelectedProduct(product)}>
                Comprar
              </Button>
            </CardContent>
          </Card>
        ))}
      </div>
    )}

    {/* CHECKOUT */}
    {selectedProduct && (
      <div className="max-w-md mx-auto p-6">
        <div className="bg-zinc-900 p-6 rounded-xl space-y-4">

          <h2 className="text-xl font-bold text-center">Finalizar compra</h2>

          <div>
            <p className="font-semibold">{selectedProduct.name}</p>
            <p className="text-green-400 font-bold">{getFinalPrice()}</p>
          </div>

          {selectedProduct && ["Freios","Pneus","Cubo"].includes(selectedProduct.category) && (
            <div>
              <p className="text-sm text-gray-400">Tipo de compra</p>
              <div className="flex gap-2 mt-1">
                <button onClick={() => setPurchaseType("unidade")} className={`flex-1 p-2 border rounded ${purchaseType === "unidade" && "bg-green-500"}`}>
                  Unidade
                </button>
                <button onClick={() => setPurchaseType("par")} className={`flex-1 p-2 border rounded ${purchaseType === "par" && "bg-green-500"}`}>
                  Par
                </button>
              </div>
            </div>
          )}

          <Input name="nome" placeholder="Nome" onChange={handleChange} />
          <Input name="telefone" placeholder="Telefone" onChange={handleChange} />
          <Input name="cep" placeholder="CEP" onChange={handleChange} />

          <Input value={formData.rua} placeholder="Rua" readOnly />
          <Input value={formData.bairro} placeholder="Bairro" readOnly />
          <Input value={formData.cidade} placeholder="Cidade" readOnly />

          <Input name="numero" placeholder="Número" onChange={handleChange} />

          <Button className="w-full bg-green-500" onClick={handleWhatsApp}>
            Finalizar no WhatsApp
          </Button>

          <Button variant="outline" onClick={() => setSelectedProduct(null)}>
            Voltar
          </Button>

        </div>
      </div>
    )}

    {/* FAQ */}
    <div className="max-w-2xl mx-auto p-6 mt-10">
      <h2 className="text-2xl font-bold text-center mb-6">Perguntas Frequentes</h2>

      <div className="space-y-4">
        <div className="bg-zinc-900 p-4 rounded-xl">
          <p className="font-semibold">Como funciona o pagamento?</p>
          <p className="text-gray-400 text-sm">O pagamento é feito via Pix. Após confirmação, enviamos seu pedido.</p>
        </div>

        <div className="bg-zinc-900 p-4 rounded-xl">
          <p className="font-semibold">Como é feito o envio?</p>
          <p className="text-gray-400 text-sm">Enviamos pelos Correios com código de rastreio.</p>
        </div>

        <div className="bg-zinc-900 p-4 rounded-xl">
          <p className="font-semibold">Tem garantia?</p>
          <p className="text-gray-400 text-sm">Garantimos envio do produto conforme anunciado.</p>
        </div>

        <div className="bg-zinc-900 p-4 rounded-xl">
          <p className="font-semibold">Quanto tempo demora a entrega?</p>
          <p className="text-gray-400 text-sm">Depende da sua região e será informado no rastreio.</p>
        </div>
      </div>
    </div>

  </div>
);
                setShowCategories(false);
              }}
              className="border px-3 py-1 rounded-full"
            >
              {cat}
            </button>
          ))}
        </div>
      )}

      {/* PRODUTOS */}
      {!selectedProduct && (
        <div className="p-6 grid md:grid-cols-3 gap-6">
          {filteredProducts.map((product, i) => (
            <Card key={i} className="bg-zinc-900 border border-zinc-700">
              <CardContent className="p-4">
                <img src={product.image} alt={product.name} className="rounded mb-3 w-full h-40 object-cover" />
                <h2 className="text-xl font-extrabold text-white leading-tight tracking-wide drop-shadow-md">{product.name}</h2>
                <p className="text-green-400">{product.price}</p>
                <Button className="w-full mt-2 bg-green-500" onClick={() => setSelectedProduct(product)}>
                  Comprar
                </Button>
              </CardContent>
            </Card>
          ))}
        </div>
      )}

      {/* CHECKOUT */}
      {selectedProduct && (
        <div className="max-w-md mx-auto p-6">
          <div className="bg-zinc-900 p-6 rounded-xl space-y-4">

            <h2 className="text-xl font-bold text-center">Finalizar compra</h2>

            <div>
              <p className="font-semibold">{selectedProduct.name}</p>
              <p className="text-green-400 font-bold">{getFinalPrice()}</p>
            </div>

            {/* TIPO DE COMPRA (SÓ ALGUMAS CATEGORIAS) */}
            {selectedProduct && ["Freios","Pneus","Cubo"].includes(selectedProduct.category) && (
              <div>
                <p className="text-sm text-gray-400">Tipo de compra</p>
                <div className="flex gap-2 mt-1">
                  <button onClick={() => setPurchaseType("unidade")} className={`flex-1 p-2 border rounded ${purchaseType === "unidade" && "bg-green-500"}`}>
                    Unidade
                  </button>
                  <button onClick={() => setPurchaseType("par")} className={`flex-1 p-2 border rounded ${purchaseType === "par" && "bg-green-500"}`}>
                    Par
                  </button>
                </div>
              </div>
            )}

            <Input name="nome" placeholder="Nome" onChange={handleChange} />
            <Input name="telefone" placeholder="Telefone" onChange={handleChange} />
            <Input name="cep" placeholder="CEP" onChange={handleChange} />

            <Input value={formData.rua} placeholder="Rua" readOnly />
            <Input value={formData.bairro} placeholder="Bairro" readOnly />
            <Input value={formData.cidade} placeholder="Cidade" readOnly />

            <Input name="numero" placeholder="Número" onChange={handleChange} />

            <Button className="w-full bg-green-500" onClick={handleWhatsApp}>
              Finalizar no WhatsApp
            </Button>

            <Button variant="outline" onClick={() => setSelectedProduct(null)}>
              Voltar
            </Button>

          </div>
        </div>
      )}

    </div>
  );
}
