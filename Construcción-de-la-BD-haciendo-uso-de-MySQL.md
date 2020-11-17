### Base de datos ###

-- phpMyAdmin SQL Dump
-- version 4.8.4
-- https://www.phpmyadmin.net/
--
-- Host: bmmivbyxszbtipce2yyw-mysql.services.clever-cloud.com:3306
-- Generation Time: Nov 17, 2020 at 09:15 PM
-- Server version: 8.0.15-5
-- PHP Version: 7.2.34

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `bmmivbyxszbtipce2yyw`
--

-- --------------------------------------------------------

--
-- Table structure for table `Administrador`
--

CREATE TABLE `Administrador` (
  `Nombre` varchar(30) NOT NULL,
  `Apellido` varchar(30) NOT NULL,
  `Documento` int(15) NOT NULL,
  `Teléfono` int(11) NOT NULL,
  `Correo` char(50) NOT NULL,
  `Contraseña` char(30) NOT NULL,
  `ID_administrador` int(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `Farmacia`
--

CREATE TABLE `Farmacia` (
  `Horarios_farmacia` datetime(6) NOT NULL,
  `Formulas` char(45) NOT NULL,
  `Dirección_farmacia` char(35) NOT NULL,
  `Nombre_farmacia` varchar(30) NOT NULL,
  `Medicamentos` varchar(40) NOT NULL,
  `ID_farmacia` int(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `Farmacia`
--

INSERT INTO `Farmacia` (`Horarios_farmacia`, `Formulas`, `Dirección_farmacia`, `Nombre_farmacia`, `Medicamentos`, `ID_farmacia`) VALUES
('2020-11-18 07:00:00.000000', 'QR 520', 'cr 33 #120-66', 'Sura', 'Vitamina B, prednisolona', 1),
('2020-11-18 07:00:00.000000', 'QR 520', 'cll 33 #10-36', 'colsubsidio', 'Acetaminofen, Tiamina', 2),
('2020-11-18 07:00:00.000000', 'QR 520', 'cr 43 #12-33', 'La rebaja', 'Dolex, Vitamina C', 3),
('2020-11-18 07:00:00.000000', 'QR 520', 'cll 23 #55-4', 'General del norte', 'Loperamina, Omeprazol', 4),
('2020-11-18 07:00:00.000000', 'QR 520', 'cr 79 #20-66', 'Confama', 'Complejo B, Hioscina', 5);

-- --------------------------------------------------------

--
-- Table structure for table `Medicamentos`
--

CREATE TABLE `Medicamentos` (
  `Fecha_lote` datetime(6) NOT NULL,
  `Lugar_medicamento` char(30) NOT NULL,
  `Nombre_medicamento` varchar(40) NOT NULL,
  `ID_medicamento` int(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `Medicamentos`
--

INSERT INTO `Medicamentos` (`Fecha_lote`, `Lugar_medicamento`, `Nombre_medicamento`, `ID_medicamento`) VALUES
('2019-09-25 03:30:00.000000', 'colsubsidio', 'Acetaminofen', 1),
('2020-08-25 04:30:00.000000', 'colsubsidio', 'Tiamina', 2),
('2019-09-10 10:00:00.000000', 'La rebaja', 'Dolex', 3),
('2019-09-25 03:30:00.000000', 'General del norte', 'Loperamina', 4),
('2019-09-25 03:30:00.000000', 'Confama', 'hioscina', 5),
('2019-09-25 03:30:00.000000', 'Sura', 'Lapdinpina', 6),
('2019-09-25 03:30:00.000000', 'Sura', 'Prednisolona', 7),
('2019-09-25 03:30:00.000000', 'General del norte', 'Orlispat', 8),
('2019-09-25 03:30:00.000000', 'Sura', 'Astromonio inhalador', 9),
('2019-09-25 03:30:00.000000', 'La rebaja', 'Losartan', 10),
('2019-09-25 03:30:00.000000', 'Colsubsidio', 'Suero fisiologico', 11),
('2019-09-25 03:30:00.000000', 'General del norte', 'Omeprazol', 12),
('2019-09-25 03:30:00.000000', 'Confama', 'Complejo B', 13),
('2019-09-25 03:30:00.000000', 'Sura', 'Vitamina B', 14),
('2019-09-25 03:30:00.000000', 'La rebaja', 'Vitamina C', 15);

-- --------------------------------------------------------

--
-- Table structure for table `Usuario`
--

CREATE TABLE `Usuario` (
  `Nombre` varchar(30) NOT NULL,
  `Apellido` varchar(30) NOT NULL,
  `Correo` char(50) NOT NULL,
  `Teléfono` int(11) NOT NULL,
  `ID_usuario` int(20) NOT NULL,
  `Contraseña` char(30) NOT NULL,
  `Documento` int(15) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `Farmacia`
--
ALTER TABLE `Farmacia`
  ADD PRIMARY KEY (`ID_farmacia`);

--
-- Indexes for table `Medicamentos`
--
ALTER TABLE `Medicamentos`
  ADD PRIMARY KEY (`ID_medicamento`);

--
-- Indexes for table `Usuario`
--
ALTER TABLE `Usuario`
  ADD PRIMARY KEY (`ID_usuario`);
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */; 
