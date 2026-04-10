# Ordj-Shop
using System;
using System.Collections.Generic;
using System.Linq;
using System.IO;
using Newtonsoft.Json;

namespace Shop
{
    // Класс для управления заказами
    public class OrderService
    {
        public List<Order> Orders; // Список всех заказов, публичное поле (нарушение инкапсуляции)
        private string path = "orders.json"; // Путь к файлу с данными
        
        public OrderService()
        {
            Orders = new List<Order>();
            // Загружаем существующие заказы при инициализации
            if (File.Exists(path))
            {
                var json = File.ReadAllText(path);
                Orders = JsonConvert.DeserializeObject<List<Order>>(json);
            }
        }
        
        // Создание нового заказа
        public int CreateOrder(string customerName, List<string> items)
        {
            var order = new Order();
            order.Customer = customerName;
            order.Items = items;
            order.Status = "New";
            order.CreatedAt = DateTime.Now;
            order.Id = Orders.Count + 1; // Потенциальная проблема: ID не уникален при удалении
            
            Orders.Add(order);
            SaveToFile();
            return order.Id;
        }
        
        // Обновление статуса заказа
        public void UpdateStatus(int orderId, string status)
        {
            var order = GetOrder(orderId);
            if (order != null)
            {
                order.Status = status;
                SaveToFile();
            }
        }
        
        // Получение заказа по ID
        public Order GetOrder(int orderId)
        {
            foreach (var o in Orders)
            {
                if (o.Id == orderId)
                    return o;
            }
            return null;
        }
        
        // Получение всех заказов клиента
        public List<Order> GetCustomerOrders(string customer)
        {
            var result = new List<Order>();
            for (int i = 0; i < Orders.Count; i++)
            {
                if (Orders[i].Customer == customer)
                    result.Add(Orders[i]);
            }
            return result;
        }
        
        // Расчет стоимости заказа
        public decimal CalculateTotal(int orderId)
        {
            var order = GetOrder(orderId);
            decimal total = 0;
            
            // Жестко закодированные цены (сложно поддерживать)
            foreach (var item in order.Items)
            {
                if (item == "Laptop") total += 1000;
                else if (item == "Mouse") total += 25;
                else if (item == "Keyboard") total += 60;
                else if (item == "Monitor") total += 300;
            }
            
            return total;
        }
        
        // Сохранение всех заказов в файл
        private void SaveToFile()
        {
            var json = JsonConvert.SerializeObject(Orders);
            File.WriteAllText(path, json);
        }
    }
    
    // Модель данных заказа
    public class Order
    {
        public int Id; // Идентификатор заказа
        public string Customer; // Имя клиента
        public List<string> Items; // Список товаров
        public string Status; // Статус заказа
        public DateTime CreatedAt; // Дата создания
        public DateTime? ShippedAt; // Дата отправки (может быть null)
        public DateTime? DeliveredAt; // Дата доставки (может быть null)
    }
    
    // Точка входа в приложение
    public class Program
    {
        static void Main()
        {
            var service = new OrderService();
            var orderId = service.CreateOrder("John Doe", new List<string> { "Laptop", "Mouse" });
            Console.WriteLine($"Order created: {orderId}");
            
            service.UpdateStatus(orderId, "Processing");
            var total = service.CalculateTotal(orderId);
            Console.WriteLine($"Total: ${total}");
            
            var orders = service.GetCustomerOrders("John Doe");
            Console.WriteLine($"Found {orders.Count} orders");
        }
    }
