```sql
-- phpMyAdmin SQL Dump
-- version 3.4.11.1deb2+deb7u8
-- http://www.phpmyadmin.net
--
-- Host: localhost
-- Erstellungszeit: 25. Sep 2018 um 11:18
-- Server Version: 5.5.55
-- PHP-Version: 5.4.45-0+deb7u8

SET SQL_MODE="NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;

--
-- Datenbank: `searx_stats`
--

-- --------------------------------------------------------

--
-- Tabellenstruktur für Tabelle `searx_engines`
--

CREATE TABLE IF NOT EXISTS `searx_engines` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `NAME` char(255) NOT NULL,
  `IS_WORKING` tinyint(1) NOT NULL,
  `ACTIVE` tinyint(1) NOT NULL,
  `LAST_UPDATE` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`ID`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=71 ;

--
-- Daten für Tabelle `searx_engines`
--

INSERT INTO `searx_engines` (`ID`, `NAME`, `IS_WORKING`, `ACTIVE`, `LAST_UPDATE`) VALUES
(1, 'wikipedia', 1, 1, '2018-09-25 03:06:06'),
(2, 'bing', 1, 1, '2018-09-25 03:01:44'),
(3, 'bing_images', 0, 1, '2018-09-25 03:01:49'),
(4, 'bing_news', 1, 1, '2018-09-25 03:01:50'),
(5, 'currency', 0, 0, '0000-00-00 00:00:00'),
(6, 'deviantart', 0, 1, '2018-09-25 03:02:27'),
(7, 'ddg_definitions', 0, 1, '2018-09-25 03:02:14'),
(8, 'duckduckgo', 0, 1, '2018-09-25 03:02:41'),
(9, 'faroo', 0, 1, '2018-09-25 03:02:53'),
(10, 'filecrop', 0, 0, '0000-00-00 00:00:00'),
(11, 'flickr', 1, 1, '2018-09-25 03:03:04'),
(12, 'general-file', 0, 1, '2018-09-25 03:03:23'),
(13, 'github', 1, 1, '2018-09-25 03:03:35'),
(14, 'google', 1, 1, '2018-09-25 03:04:04'),
(15, 'google_images', 0, 1, '2018-09-25 03:04:07'),
(16, 'google_news', 0, 1, '2018-09-25 03:04:12'),
(17, 'openstreetmap', 1, 1, '2018-09-25 03:04:50'),
(18, 'photon', 1, 1, '2018-09-25 03:04:50'),
(19, 'piratebay', 0, 1, '2018-09-25 03:04:56'),
(20, 'kickass', 0, 1, '2018-09-25 03:04:44'),
(21, 'soundcloud', 0, 1, '2018-09-25 03:05:24'),
(22, 'stackoverflow', 1, 1, '2018-09-25 03:05:26'),
(23, 'startpage', 1, 1, '2018-09-25 03:05:27'),
(24, 'ixquick', 1, 1, '2018-09-25 03:04:36'),
(25, 'twitter', 0, 1, '2018-09-25 03:05:55'),
(26, 'uncyclopedia', 0, 0, '0000-00-00 00:00:00'),
(27, 'urbandictionary', 0, 0, '0000-00-00 00:00:00'),
(28, 'yahoo', 1, 1, '2018-09-25 03:06:25'),
(29, 'yahoo_news', 0, 1, '2018-09-25 03:06:31'),
(30, 'youtube', 1, 1, '2018-09-25 03:06:39'),
(31, 'dailymotion', 1, 1, '2018-09-25 03:02:05'),
(32, 'vimeo', 0, 1, '2018-09-25 03:06:03'),
(33, 'yacy', 0, 1, '2018-09-25 03:06:23'),
(34, 'photon', 1, 1, '2018-09-25 03:04:51'),
(35, '500px', 0, 1, '2018-09-25 03:01:39'),
(36, 'searchcode_code', 1, 1, '2018-09-25 03:05:19'),
(37, 'searchcode_doc', 1, 1, '2018-09-25 03:05:20'),
(38, 'subtitleseeker', 0, 1, '2018-09-25 03:05:36'),
(39, 'deezer', 1, 1, '2018-09-25 03:02:16'),
(40, 'digg', 0, 1, '2018-09-25 03:02:32'),
(41, 'google_play_apps', 1, 1, '2018-09-25 03:04:14'),
(42, 'google_play_movies', 1, 1, '2018-09-25 03:04:15'),
(43, 'google_play_music', 1, 1, '2018-09-25 03:04:16'),
(44, 'btdigg', 0, 1, '2018-09-25 03:02:03'),
(45, 'mixcloud', 1, 1, '2018-09-25 03:04:45'),
(46, '1x', 1, 1, '2018-09-25 03:01:28'),
(47, 'gigablast', 0, 1, '2018-09-25 03:03:33'),
(48, 'blekko_images', 0, 1, '2018-09-25 03:01:59'),
(49, 'qwant', 0, 1, '2018-09-25 03:05:03'),
(50, 'qwant_images', 0, 1, '2018-09-25 03:05:07'),
(51, 'qwant_news', 0, 1, '2018-09-25 03:05:11'),
(52, 'qwant_social', 0, 1, '2018-09-25 03:05:16'),
(53, 'swisscows', 0, 1, '2018-09-25 03:05:44'),
(54, 'wikidata', 1, 1, '2018-09-25 03:06:04'),
(55, 'yandex', 0, 1, '2018-09-25 03:06:37'),
(56, 'frinkiac', 1, 1, '2018-09-25 03:03:05'),
(57, 'arch_linux_wiki', 1, 1, '2018-09-25 03:01:41'),
(58, 'base', 1, 1, '2018-09-25 03:01:43'),
(59, 'wolframalpha', 1, 1, '2018-09-25 03:06:12'),
(60, 'bitbucket', 1, 1, '2018-09-25 03:01:52'),
(61, 'erowid', 1, 1, '2018-09-25 03:02:44'),
(62, 'fdroid', 0, 1, '2018-09-25 03:03:01'),
(63, 'gitlab', 0, 1, '2018-09-25 03:04:02'),
(64, 'geektimes', 0, 1, '2018-09-25 03:03:12'),
(65, 'habrahabr', 0, 1, '2018-09-25 03:04:26'),
(66, 'nyaa', 0, 1, '2018-09-25 03:04:48'),
(67, 'reddit', 1, 1, '2018-09-25 03:05:18'),
(68, 'tokyotoshokan', 1, 1, '2018-09-25 03:05:46'),
(69, 'torrentz', 0, 1, '2018-09-25 03:05:50'),
(70, 'https://search.alecpap.com', 0, 1, '2018-09-25 03:04:33');

-- --------------------------------------------------------

--
-- Tabellenstruktur für Tabelle `searx_instances`
--

CREATE TABLE IF NOT EXISTS `searx_instances` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `URL` char(255) NOT NULL,
  `VERSION_STRING` char(64) NOT NULL,
  `RETURN_CODE` int(11) NOT NULL,
  `ACTIVE` tinyint(1) NOT NULL,
  `LAST_UPDATE` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`ID`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=82 ;

--
-- Daten für Tabelle `searx_instances`
--

INSERT INTO `searx_instances` (`ID`, `URL`, `VERSION_STRING`, `RETURN_CODE`, `ACTIVE`, `LAST_UPDATE`) VALUES
(1, 'https://searx.me', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:01'),
(2, 'https://searx.0x2a.tk/', 'searx/0.5.0', 200, 0, '2014-12-19 18:02:09'),
(3, 'https://searx.oe5tpo.com', 'searx/0.9.0', 200, 1, '2018-09-25 03:00:18'),
(4, 'https://seeks.okhin.fr', '', 0, 1, '2018-09-25 03:00:18'),
(5, 'https://quackquackgo.nl', '', 0, 1, '2018-09-25 03:00:19'),
(6, 'https://seeks.hsbp.org', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:02'),
(7, 'https://searx.scriptores.com', '', 0, 1, '2018-09-25 03:00:19'),
(8, 'https://searx.coding4schoki.org', 'searx/0.8.1', 200, 1, '2018-09-25 03:00:18'),
(9, 'https://searx.netzspielplatz.de', '', 403, 1, '2018-09-25 03:00:36'),
(10, 'https://searx.laquadrature.net', 'searx/0.13.1', 200, 1, '2018-09-25 03:00:16'),
(11, 'https://searx.kiberpipa.org', '', 0, 1, '2018-09-25 03:00:19'),
(12, 'https://searx.volcanis.me', '', 0, 1, '2018-09-25 03:00:20'),
(13, 'https://search.trashserver.net', '', 0, 1, '2018-09-25 03:00:20'),
(14, 'https://searx.brihx.fr', '', 200, 1, '2018-09-25 03:00:31'),
(15, 'https://search.kujiu.org', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:02'),
(16, 'https://searx.new-admin.net', '', 408, 1, '2018-09-25 03:00:48'),
(17, 'https://search.homecomputing.fr', '', 401, 1, '2018-09-25 03:00:32'),
(18, 'https://posativ.org/search', '', 410, 1, '2018-09-25 03:01:18'),
(19, 'https://search.viewskew.com', '', 0, 1, '2018-09-25 03:00:21'),
(20, 'https://searx.potato.hu', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:08'),
(21, 'https://s3arch.eu', '', 408, 1, '2018-09-25 03:00:58'),
(22, 'https://searx.32bitflo.at', '', 502, 1, '2018-09-25 03:01:19'),
(23, 'https://searx.danny-korpan.de', '', 0, 1, '2018-09-25 03:00:21'),
(24, 'http://suche.linuxundich.de/', '', 0, 1, '2018-09-25 03:00:21'),
(25, 'https://www.privatesearch.io', '', 0, 1, '2018-09-25 03:00:21'),
(26, 'https://search.xtx.biz', '', 0, 1, '2018-09-25 03:00:21'),
(27, 'https://searx.jeanphilippemorvan.info', '', 0, 1, '2018-09-25 03:00:21'),
(28, 'https://search.deblan.org', '', 503, 1, '2018-09-25 03:01:21'),
(29, 'https://framabee.org', 'searx/0.13.1', 200, 1, '2018-09-25 03:00:16'),
(30, 'https://search.static.lu', '', 0, 1, '2018-09-25 03:00:21'),
(31, 'https://search.jpope.org', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:08'),
(32, 'https://libertad.pw/searx', '', 0, 1, '2018-09-25 03:00:21'),
(33, 'https://search.baratheon.uk', '', 0, 1, '2018-09-25 03:00:21'),
(34, 'https://searx.fossencdi.org', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:08'),
(35, 'https://searx.info', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:09'),
(36, 'https://some.shady.website/search/', '', 404, 1, '2018-09-25 03:00:38'),
(37, 'https://blackholeroutercondition.com', '', 0, 1, '2018-09-25 03:00:22'),
(38, 'https://search.matrix.ac', '', 0, 1, '2018-09-25 03:00:22'),
(39, 'https://suche.elaon.de', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:10'),
(40, 'https://www.searx.de', 'searx/0.11.0', 200, 1, '2018-09-25 03:00:16'),
(41, 'https://www.ready.pm/', '', 0, 1, '2018-09-25 03:00:23'),
(43, 'https://searx.schrodinger.io', '', 0, 1, '2018-09-25 03:00:23'),
(44, 'https://searx.nulltime.net', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:10'),
(45, 'https://suche.blackit.de/searx/', '', 0, 1, '2018-09-25 03:00:23'),
(46, 'https://searx.drakonix.net', 'searx/0.10.0', 200, 1, '2018-09-25 03:00:17'),
(47, 'https://www.heraut.eu/search/', '', 404, 0, '2018-04-19 14:23:13'),
(48, 'https://searx.aquilenet.fr', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:11'),
(49, 'https://search.azkware.net', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:11'),
(50, 'https://iguana.cubeclan.ch/searx', '', 0, 1, '2018-09-25 03:00:23'),
(51, 'https://www.searx.space/', '', 0, 1, '2018-09-25 03:00:23'),
(52, 'http://s.n0.is', '', 0, 1, '2018-09-25 03:00:23'),
(53, 'https://search.alecpap.com', '', 502, 1, '2018-09-25 03:01:21'),
(54, 'https://www.citizen-cam.de', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:12'),
(55, 'https://searx.techregion.de/', '', 0, 1, '2018-09-25 03:00:24'),
(56, 'https://search.8892.ch', '', 408, 1, '2018-09-25 03:01:08'),
(57, 'https://search.st8.at', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:12'),
(58, 'https://search.kosebamse.com', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:13'),
(59, 'https://perfectpixel.de/searx/', 'searx/0.11.0', 200, 1, '2018-09-25 03:00:17'),
(60, 'https://search.4ray.co', '', 0, 1, '2018-09-25 03:00:24'),
(61, 'https://search.paviro.de', '', 0, 1, '2018-09-25 03:00:27'),
(62, 'https://searx.infini.fr', 'searx/0.10.0', 200, 1, '2018-09-25 03:00:18'),
(63, 'https://searx.at', 'searx/0.14.0', 200, 1, '2018-09-25 03:01:21'),
(64, 'https://search.kakise.xyz', '', 0, 1, '2018-09-25 03:00:27'),
(65, 'https://search.mypsc.ca', '', 0, 1, '2018-09-25 03:00:27'),
(66, 'https://recherche.monpsc.ca', '', 0, 1, '2018-09-25 03:00:27'),
(67, 'https://www.search404.io', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:13'),
(68, 'https://rubri.co', '', 0, 1, '2018-09-25 03:00:28'),
(69, 'https://searx.remote-shell.net', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:14'),
(70, 'https://s.matejc.com', '', 0, 1, '2018-09-25 03:00:28'),
(71, 'https://win8linux.nohost.me/searx', '', 408, 1, '2018-09-25 03:01:18'),
(72, 'https://searx.glibre.net', '', 0, 1, '2018-09-25 03:00:31'),
(73, 'https://searx.dk', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:14'),
(74, 'https://searx.abenthung.it', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:14'),
(75, 'https://search.disroot.org', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:15'),
(76, 'https://searx.steinscraft.net', '', 521, 1, '2018-09-25 03:01:22'),
(77, 'https://pigtown.news/searx', '', 0, 1, '2018-09-25 03:00:31'),
(78, 'https://searx.moe', '', 403, 1, '2018-09-25 03:00:36'),
(79, 'https://search.krosos.org', '', 0, 1, '2018-09-25 03:00:31'),
(80, 'https://searx.fi', '', 401, 1, '2018-09-25 03:00:35'),
(81, 'https://icebal.com', 'searx/0.14.0', 200, 1, '2018-09-25 03:00:15');

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```