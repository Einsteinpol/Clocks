# Clocks
Hardwork
% extends 'base.html' %}

{% block title %}KWERA FASHIONS | Home{% endblock %}

{% block content %}
<section class="hero">
    <div class="container hero-content">
        <div>
            <p class="eyebrow">New Collection</p>
            <h1>Style That Speaks for You</h1>
            <p class="hero-text">Discover fashionable clothing, accessories, and trending pieces from KWERA FASHIONS.</p>
            <div class="hero-actions">
                <a class="btn btn-primary" href="{{ url_for('products') }}">Shop Now</a>
                <a class="btn btn-secondary" href="{{ url_for('upload') }}">Upload Product</a>
            </div>
        </div>
        <div class="hero-card">
