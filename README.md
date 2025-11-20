# ToolBarControls.Avalonia

[![NuGet](https://img.shields.io/nuget/v/Tulesha.ToolBarControls.Avalonia)](https://www.nuget.org/packages/Tulesha.ToolBarControls.Avalonia) [![downloads](https://img.shields.io/nuget/dt/Tulesha.ToolBarControls.Avalonia)](https://www.nuget.org/packages/Tulesha.ToolBarControls.Avalonia)

## Description

ToolBar and ToolBarTray controls for Avalonia (port of WPF)

## ToolBar API

| Property Name    | Value          | Description                                            |
|------------------|----------------|--------------------------------------------------------|
| Orientation      | `Orientation`  | Defines the orientation of the `ToolBar`               |
| Band             | `int`          | Defines which group the `Toolbar` has                  |
| BandIndex        | `int`          | Defines which index in group the `ToolBar` has         |
| IsOverflowOpen   | `bool`         | Defines whether the overflow menu `ToolBar` is open    |
| HasOverflowItems | `bool`         | Defines whether the `Toolbar` has overflowing elements |
| IsOverflowItem   | `bool`         | Defines is the `ToolBar` item overflowing              |
| OverflowMode     | `OverflowMode` | Defines the overflow mode of the `ToolBar`             |

## ToolBarTray API

| Property Name | Value                 | Description                                                                             |
|---------------|-----------------------|-----------------------------------------------------------------------------------------|
| Background    | `IBrush?`             | Defines the background of `ToolBarTray`                                                 |
| Orientation   | `Orientation`         | Defines the orientation of the `ToolBarTray` (affect to `ToolBar.Orientation` Property) |
| IsLocked      | `bool`                | Defines whether the `ToolBarTray` is locked                                             |
| ToolBars      | `Collection<ToolBar>` | Defines `Content` of `ToolBarTray`                                                      |

## ToolBar.Demo

![](https://github.com/Tulesha/ToolBarControls.Avalonia/blob/main/workflows/ToolBarSample.gif)

## ToolBarTray.Demo

![](https://github.com/Tulesha/ToolBarControls.Avalonia/blob/main/workflows/ToolBarTraySample.gif)
